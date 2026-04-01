[index.js](https://github.com/user-attachments/files/26416720/index.js)
# Mercado Pago Configuration
# Usar credenciales de Sandbox para pruebas
MP_ACCESS_TOKEN=TEST-8374246081994149-040105-8c5f3b9e8b1b2c3d4e5f6a7b8c9d0e1f-123456789

# Puerto del servidor
PORT=3001

const express = require('express');
const cors = require('cors');
const path = require('path');
const { MercadoPagoConfig, Preference } = require('mercadopago');
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 3001;

// Middleware
app.use(cors());
app.use(express.json());

// Configuración de Mercado Pago
// Usar credenciales de sandbox para pruebas
const client = new MercadoPagoConfig({ 
  accessToken: process.env.MP_ACCESS_TOKEN || 'TEST-0000000000000000-000000-00000000000000000000000000000000-000000000'
});

// Crear preferencia de pago
app.post('/api/create-preference', async (req, res) => {
  try {
    const { items, payer } = req.body;

    const preference = new Preference(client);
    
    const preferenceData = {
      items: items.map(item => ({
        id: item.id,
        title: item.title,
        description: item.description,
        picture_url: item.picture_url,
        category_id: 'games',
        quantity: item.quantity,
        currency_id: 'CLP',
        unit_price: item.unit_price
      })),
      payer: {
        name: payer?.name || '',
        email: payer?.email || '',
        phone: {
          number: payer?.phone || ''
        }
      },
      back_urls: {
        success: `${req.headers.origin}/pago-exitoso`,
        failure: `${req.headers.origin}/pago-fallido`,
        pending: `${req.headers.origin}/pago-pendiente`
      },
      auto_return: 'approved',
      notification_url: `${req.protocol}://${req.get('host')}/api/webhook`,
      statement_descriptor: 'GIANTFIESTA',
      external_reference: `ORDER-${Date.now()}`,
    };

    const response = await preference.create({ body: preferenceData });

    res.json({
      id: response.id,
      init_point: response.init_point,
      sandbox_init_point: response.sandbox_init_point
    });
  } catch (error) {
    console.error('Error creating preference:', error);
    res.status(500).json({ 
      error: 'Error al crear la preferencia de pago',
      details: error.message 
    });
  }
});

// Webhook para recibir notificaciones de Mercado Pago
app.post('/api/webhook', async (req, res) => {
  try {
    const { type, data } = req.body;
    
    console.log('Webhook received:', { type, data });
    
    // Procesar notificación de pago
    if (type === 'payment') {
      const paymentId = data.id;
      // Aquí puedes verificar el estado del pago y actualizar tu base de datos
      console.log(`Payment notification received: ${paymentId}`);
    }
    
    res.status(200).send('OK');
  } catch (error) {
    console.error('Webhook error:', error);
    res.status(500).send('Error');
  }
});

// Verificar estado de pago
app.get('/api/payment/:paymentId', async (req, res) => {
  try {
    const { Payment } = require('mercadopago');
    const payment = new Payment(client);
    
    const paymentData = await payment.get({ id: req.params.paymentId });
    
    res.json(paymentData);
  } catch (error) {
    console.error('Error fetching payment:', error);
    res.status(500).json({ error: 'Error al obtener información del pago' });
  }
});

// Health check
app.get('/api/health', (req, res) => {
  res.json({ status: 'OK', service: 'Giantfiesta Payment API' });
});

// Serve static files from the React app in production
if (process.env.NODE_ENV === 'production') {
  // Serve static files
  app.use(express.static(path.join(__dirname, '../dist')));

  // Handle React routing, return all requests to React app
  app.get('*', (req, res) => {
    // Don't interfere with API routes
    if (req.path.startsWith('/api/')) {
      return res.status(404).json({ error: 'API endpoint not found' });
    }
    res.sendFile(path.join(__dirname, '../dist/index.html'));
  });
}

app.listen(PORT, () => {
  console.log(`🚀 Server running on port ${PORT}`);
  console.log(`💳 Mercado Pago integration ready`);
  if (process.env.NODE_ENV === 'production') {
    console.log(`📁 Serving static files from ../dist`);
  }
});
