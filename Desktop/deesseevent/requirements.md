# 🎯 PLAN COMPLET DE DÉVELOPPEMENT WEB - DEESSE EVENT
## Application React + Supabase pour Agence Événementielle Premium

---

## 📊 PHASE 1 : ANALYSE STRATÉGIQUE & POSITIONNEMENT

### 1.1 Analyse du branding existant

**Identité visuelle DEESSE EVENT :**
- **Violet profond (#2E1A47 / #3D2463)** : Royauté, luxe, exclusivité
- **Or (#D4AF37 / #F4C430)** : Prestige, excellence, richesse
- **Couronne de lauriers** : Victoire, distinction, excellence
- **Typographie élégante** : Serif pour le nom, moderne pour le reste

**Positionnement déduit :**
- Segment : **Haut de gamme / Premium**
- Cible : Classe moyenne supérieure et aisée
- Différenciation : Service complet clé-en-main
- Promesse : Excellence et raffinement à l'africaine

**Forces du branding actuel :**
✅ Identité visuelle forte et cohérente
✅ Palette de couleurs distinctive
✅ Logo professionnel et mémorable
✅ Positionnement luxe clair

### 1.2 Objectifs business prioritaires

**Objectif primaire :**
Générer des demandes de devis qualifiées (minimum 30/mois après 3 mois)

**Objectifs secondaires :**
1. Établir DEESSE EVENT comme référence premium à Yaoundé
2. Construire une bibliothèque visuelle de réalisations
3. Éduquer le marché sur l'offre complète (pas juste décoration)
4. Faciliter la prise de contact immédiate (WhatsApp prioritaire)
5. Créer une expérience utilisateur mémorable qui reflète le service

### 1.3 Personas cibles affinés

**Persona 1 : Marianne - La future mariée exigeante**
- 27 ans, cadre dans multinationale
- Budget mariage : 3-8M FCFA
- Recherche : Prestataire unique pour tout gérer
- Pain point : Peur que ce ne soit pas à la hauteur de ses attentes
- Motivation : Instagram-worthy, stress-free
- Canal : Instagram > Site web > WhatsApp

**Persona 2 : Patrick - Responsable événements corporate**
- 38 ans, Directeur Communication
- Budget événement : 2-5M FCFA
- Recherche : Fiabilité, références, facture
- Pain point : Besoin de garanties, délais respectés
- Motivation : Événement professionnel impeccable
- Canal : Google > Site web > Email/Téléphone

**Persona 3 : La famille Nkolo - Organisateurs baptême**
- 40-55 ans, décision collective
- Budget : 500K-2M FCFA
- Recherche : Confiance, recommandation, rapport qualité/prix
- Pain point : Budget limité mais veut impressionner
- Motivation : Célébration mémorable sans se ruiner
- Canal : Facebook > WhatsApp > Visite physique

---

## 🏗️ PHASE 2 : ARCHITECTURE TECHNIQUE COMPLÈTE

### 2.1 Stack technologique recommandée

#### **Frontend : React 18+ avec Vite**

**Pourquoi React + Vite (pas Create React App) :**
✅ Performance exceptionnelle (build ultra-rapide)
✅ Hot Module Replacement instantané
✅ Bundle size optimisé (crucial pour connexions lentes)
✅ Configuration moderne et minimaliste
✅ Support TypeScript natif
✅ Écosystème riche de libraries

**Stack frontend complète :**
```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.20.0",
    "@supabase/supabase-js": "^2.39.0",
    "framer-motion": "^10.16.0",
    "react-hook-form": "^7.48.0",
    "zustand": "^4.4.0",
    "react-intersection-observer": "^9.5.0",
    "swiper": "^11.0.0",
    "react-hot-toast": "^2.4.0",
    "date-fns": "^2.30.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.2.0",
    "tailwindcss": "^3.3.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "eslint": "^8.54.0",
    "prettier": "^3.1.0"
  }
}
```

**Justification des choix clés :**
- **React Router v6** : Navigation SPA moderne
- **Framer Motion** : Animations fluides et élégantes
- **React Hook Form** : Gestion formulaires performante
- **Zustand** : State management léger (pas besoin Redux pour ce projet)
- **Swiper** : Carrousels/galleries tactiles optimisés mobile
- **React Hot Toast** : Notifications élégantes
- **Tailwind CSS** : Styling rapide + design system cohérent

#### **Backend : Supabase (Backend-as-a-Service)**

**RÉPONSE À LA QUESTION : Backend nécessaire ? OUI mais simplifié**

**Option recommandée : Supabase comme backend unique**

**Pourquoi Supabase suffit (pas besoin Node.js/Express séparé) :**
✅ Base de données PostgreSQL puissante
✅ Authentification intégrée (admin dashboard futur)
✅ Storage pour images (portfolio)
✅ Edge Functions (si logique métier complexe nécessaire)
✅ Real-time (commentaires futurs, chat admin)
✅ Row Level Security (sécurité des données)
✅ API REST auto-générée
✅ Webhooks pour intégrations tierces

**Quand ajouter un backend Node.js/Express séparé :**
❌ **PAS nécessaire pour MVP** car :
- Formulaires → Supabase Database Functions
- Upload images → Supabase Storage
- Email notifications → Supabase Edge Functions + Resend/SendGrid
- Paiements futurs → Supabase Edge Functions + API tierce

✅ **Envisager backend séparé SEULEMENT si :**
- Logique métier très complexe (calculs devis dynamiques avancés)
- Intégrations multiples APIs tierces lourdes
- Traitement de données intensif
- Microservices architecture

**Pour DEESSE EVENT : Supabase seul = parfait**

#### **Architecture Supabase recommandée**

```
SUPABASE PROJECT
│
├── Database (PostgreSQL)
│   ├── Tables principales
│   ├── Views pour queries complexes
│   ├── Functions pour logique business
│   └── Triggers pour automation
│
├── Storage (Images/Documents)
│   ├── Bucket: portfolio-images
│   ├── Bucket: team-photos
│   └── Bucket: testimonials
│
├── Edge Functions (Serverless)
│   ├── send-quote-email
│   ├── process-contact-form
│   └── generate-invoice (futur)
│
└── Auth (Futur admin dashboard)
    └── Admin users authentication
```

### 2.2 Schéma de base de données Supabase

```sql
-- ============================================
-- TABLE: services
-- Description: Liste des services offerts
-- ============================================
CREATE TABLE services (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  title VARCHAR(100) NOT NULL,
  slug VARCHAR(100) UNIQUE NOT NULL,
  description TEXT NOT NULL,
  short_description VARCHAR(200),
  icon_name VARCHAR(50), -- Nom de l'icône (ex: 'wedding', 'corporate')
  image_url TEXT,
  price_starting_from INTEGER, -- Prix en FCFA
  features JSONB, -- ["Feature 1", "Feature 2"]
  is_featured BOOLEAN DEFAULT false,
  display_order INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Index pour performance
CREATE INDEX idx_services_slug ON services(slug);
CREATE INDEX idx_services_featured ON services(is_featured);

-- ============================================
-- TABLE: portfolio_events
-- Description: Événements réalisés (portfolio)
-- ============================================
CREATE TABLE portfolio_events (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  title VARCHAR(150) NOT NULL,
  slug VARCHAR(150) UNIQUE NOT NULL,
  event_type VARCHAR(50) NOT NULL, -- 'mariage', 'anniversaire', 'corporate', etc.
  event_date DATE,
  location VARCHAR(200),
  client_name VARCHAR(100), -- Optionnel, anonymisé si nécessaire
  description TEXT,
  number_of_guests INTEGER,
  services_provided JSONB, -- ["Décoration", "Traiteur", "MC"]
  cover_image_url TEXT NOT NULL,
  is_featured BOOLEAN DEFAULT false,
  is_published BOOLEAN DEFAULT true,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Index
CREATE INDEX idx_portfolio_event_type ON portfolio_events(event_type);
CREATE INDEX idx_portfolio_featured ON portfolio_events(is_featured);
CREATE INDEX idx_portfolio_published ON portfolio_events(is_published);

-- ============================================
-- TABLE: portfolio_images
-- Description: Images des événements (galerie)
-- ============================================
CREATE TABLE portfolio_images (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  event_id UUID REFERENCES portfolio_events(id) ON DELETE CASCADE,
  image_url TEXT NOT NULL,
  thumbnail_url TEXT, -- Version optimisée pour grid
  caption TEXT,
  display_order INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Index
CREATE INDEX idx_portfolio_images_event ON portfolio_images(event_id);

-- ============================================
-- TABLE: testimonials
-- Description: Témoignages clients
-- ============================================
CREATE TABLE testimonials (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  client_name VARCHAR(100) NOT NULL,
  client_photo_url TEXT,
  event_type VARCHAR(50),
  event_date DATE,
  rating INTEGER CHECK (rating >= 1 AND rating <= 5),
  testimonial_text TEXT NOT NULL,
  is_featured BOOLEAN DEFAULT false,
  is_published BOOLEAN DEFAULT true,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Index
CREATE INDEX idx_testimonials_featured ON testimonials(is_featured);
CREATE INDEX idx_testimonials_published ON testimonials(is_published);

-- ============================================
-- TABLE: team_members
-- Description: Membres de l'équipe
-- ============================================
CREATE TABLE team_members (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  full_name VARCHAR(100) NOT NULL,
  role VARCHAR(100) NOT NULL,
  photo_url TEXT,
  bio TEXT,
  display_order INTEGER DEFAULT 0,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- ============================================
-- TABLE: quote_requests
-- Description: Demandes de devis
-- ============================================
CREATE TABLE quote_requests (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  full_name VARCHAR(100) NOT NULL,
  email VARCHAR(150),
  phone VARCHAR(20) NOT NULL,
  whatsapp VARCHAR(20),
  event_type VARCHAR(50) NOT NULL,
  event_date DATE,
  estimated_guests INTEGER,
  location VARCHAR(200),
  message TEXT,
  services_interested JSONB, -- ["Décoration", "Traiteur"]
  budget_range VARCHAR(50), -- "500k-1M", "1M-3M", etc.
  status VARCHAR(20) DEFAULT 'new', -- 'new', 'contacted', 'quoted', 'converted', 'lost'
  source VARCHAR(50), -- 'website', 'facebook', 'instagram', 'referral'
  admin_notes TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Index pour dashboard admin
CREATE INDEX idx_quote_requests_status ON quote_requests(status);
CREATE INDEX idx_quote_requests_created ON quote_requests(created_at DESC);
CREATE INDEX idx_quote_requests_event_type ON quote_requests(event_type);

-- ============================================
-- TABLE: contact_messages
-- Description: Messages page contact
-- ============================================
CREATE TABLE contact_messages (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  full_name VARCHAR(100) NOT NULL,
  email VARCHAR(150),
  phone VARCHAR(20) NOT NULL,
  subject VARCHAR(200),
  message TEXT NOT NULL,
  status VARCHAR(20) DEFAULT 'unread', -- 'unread', 'read', 'replied'
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- ============================================
-- TABLE: faqs
-- Description: Questions fréquentes
-- ============================================
CREATE TABLE faqs (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  question TEXT NOT NULL,
  answer TEXT NOT NULL,
  category VARCHAR(50), -- 'pricing', 'booking', 'services', etc.
  display_order INTEGER DEFAULT 0,
  is_published BOOLEAN DEFAULT true,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- ============================================
-- TABLE: site_settings
-- Description: Paramètres globaux du site
-- ============================================
CREATE TABLE site_settings (
  key VARCHAR(50) PRIMARY KEY,
  value JSONB NOT NULL,
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Données initiales
INSERT INTO site_settings (key, value) VALUES
('contact_info', '{
  "phone": "+237 655 772 303",
  "phone_alt": "+237 682 374 243",
  "email": "deesseevent237@gmail.com",
  "address": "Yaoundé, Cameroun",
  "hours": "Lun-Ven: 8h-18h, Sam: 9h-15h"
}'::jsonb),
('social_media', '{
  "facebook": "",
  "instagram": "",
  "linkedin": "",
  "tiktok": ""
}'::jsonb),
('hero_section', '{
  "title": "Transformez vos rêves en souvenirs inoubliables",
  "subtitle": "Organisation complète d'événements premium à Yaoundé",
  "image_url": ""
}'::jsonb);

-- ============================================
-- VIEWS pour queries optimisées
-- ============================================

-- Vue: Featured portfolio avec nombre d'images
CREATE VIEW featured_portfolio_with_images AS
SELECT 
  pe.*,
  COUNT(pi.id) as image_count
FROM portfolio_events pe
LEFT JOIN portfolio_images pi ON pe.id = pi.event_id
WHERE pe.is_published = true AND pe.is_featured = true
GROUP BY pe.id
ORDER BY pe.event_date DESC;

-- Vue: Statistics pour dashboard admin
CREATE VIEW admin_dashboard_stats AS
SELECT
  (SELECT COUNT(*) FROM quote_requests WHERE status = 'new') as pending_quotes,
  (SELECT COUNT(*) FROM quote_requests WHERE created_at > NOW() - INTERVAL '30 days') as quotes_this_month,
  (SELECT COUNT(*) FROM portfolio_events WHERE is_published = true) as published_events,
  (SELECT COUNT(*) FROM contact_messages WHERE status = 'unread') as unread_messages;

-- ============================================
-- FUNCTIONS pour logique business
-- ============================================

-- Function: Mise à jour automatique updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Trigger pour tables concernées
CREATE TRIGGER update_services_updated_at BEFORE UPDATE ON services
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_portfolio_events_updated_at BEFORE UPDATE ON portfolio_events
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_quote_requests_updated_at BEFORE UPDATE ON quote_requests
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- Function: Recherche full-text portfolio
CREATE OR REPLACE FUNCTION search_portfolio(search_term TEXT)
RETURNS TABLE (
  id UUID,
  title VARCHAR,
  event_type VARCHAR,
  description TEXT,
  cover_image_url TEXT,
  relevance REAL
) AS $$
BEGIN
  RETURN QUERY
  SELECT 
    pe.id,
    pe.title,
    pe.event_type,
    pe.description,
    pe.cover_image_url,
    ts_rank(
      to_tsvector('french', pe.title || ' ' || pe.description),
      plainto_tsquery('french', search_term)
    ) AS relevance
  FROM portfolio_events pe
  WHERE 
    pe.is_published = true
    AND (
      to_tsvector('french', pe.title || ' ' || pe.description) @@ plainto_tsquery('french', search_term)
      OR pe.event_type ILIKE '%' || search_term || '%'
    )
  ORDER BY relevance DESC, pe.event_date DESC
  LIMIT 20;
END;
$$ LANGUAGE plpgsql;

-- ============================================
-- ROW LEVEL SECURITY (RLS)
-- ============================================

-- Activer RLS
ALTER TABLE services ENABLE ROW LEVEL SECURITY;
ALTER TABLE portfolio_events ENABLE ROW LEVEL SECURITY;
ALTER TABLE portfolio_images ENABLE ROW LEVEL SECURITY;
ALTER TABLE testimonials ENABLE ROW LEVEL SECURITY;
ALTER TABLE team_members ENABLE ROW LEVEL SECURITY;
ALTER TABLE faqs ENABLE ROW LEVEL SECURITY;

-- Policy: Lecture publique pour contenu publié
CREATE POLICY "Public read access for published services"
ON services FOR SELECT
USING (true);

CREATE POLICY "Public read access for published portfolio"
ON portfolio_events FOR SELECT
USING (is_published = true);

CREATE POLICY "Public read access for portfolio images"
ON portfolio_images FOR SELECT
USING (
  EXISTS (
    SELECT 1 FROM portfolio_events 
    WHERE id = portfolio_images.event_id 
    AND is_published = true
  )
);

CREATE POLICY "Public read access for published testimonials"
ON testimonials FOR SELECT
USING (is_published = true);

CREATE POLICY "Public read access for active team"
ON team_members FOR SELECT
USING (is_active = true);

CREATE POLICY "Public read access for published faqs"
ON faqs FOR SELECT
USING (is_published = true);

-- Policy: Insertion publique pour demandes
CREATE POLICY "Public insert access for quote requests"
ON quote_requests FOR INSERT
WITH CHECK (true);

CREATE POLICY "Public insert access for contact messages"
ON contact_messages FOR INSERT
WITH CHECK (true);
```

### 2.3 Structure des dossiers React (Architecture professionnelle)

```
deesse-event/
│
├── public/
│   ├── favicon.ico
│   ├── logo-white.png
│   └── og-image.jpg
│
├── src/
│   │
│   ├── assets/
│   │   ├── images/
│   │   │   ├── hero/
│   │   │   ├── services/
│   │   │   └── decorative/
│   │   ├── icons/
│   │   │   └── service-icons/
│   │   └── fonts/
│   │       ├── playfair-display/
│   │       └── montserrat/
│   │
│   ├── components/
│   │   │
│   │   ├── common/
│   │   │   ├── Button.jsx
│   │   │   ├── Input.jsx
│   │   │   ├── Select.jsx
│   │   │   ├── Textarea.jsx
│   │   │   ├── Card.jsx
│   │   │   ├── Modal.jsx
│   │   │   ├── LoadingSpinner.jsx
│   │   │   └── ErrorBoundary.jsx
│   │   │
│   │   ├── layout/
│   │   │   ├── Header.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── Navigation.jsx
│   │   │   ├── MobileMenu.jsx
│   │   │   └── WhatsAppButton.jsx
│   │   │
│   │   ├── home/
│   │   │   ├── HeroSection.jsx
│   │   │   ├── ServicesPreview.jsx
│   │   │   ├── PortfolioHighlight.jsx
│   │   │   ├── TestimonialsCarousel.jsx
│   │   │   ├── ProcessSteps.jsx
│   │   │   ├── WhyChooseUs.jsx
│   │   │   └── CTASection.jsx
│   │   │
│   │   ├── services/
│   │   │   ├── ServiceCard.jsx
│   │   │   ├── ServiceDetail.jsx
│   │   │   ├── ServiceFeatureList.jsx
│   │   │   └── PricingInfo.jsx
│   │   │
│   │   ├── portfolio/
│   │   │   ├── PortfolioGrid.jsx
│   │   │   ├── PortfolioCard.jsx
│   │   │   ├── PortfolioFilter.jsx
│   │   │   ├── EventDetailModal.jsx
│   │   │   └── ImageGallery.jsx
│   │   │
│   │   ├── about/
│   │   │   ├── StorySection.jsx
│   │   │   ├── MissionVision.jsx
│   │   │   ├── TeamGrid.jsx
│   │   │   ├── TeamMemberCard.jsx
│   │   │   └── StatsCounter.jsx
│   │   │
│   │   ├── contact/
│   │   │   ├── ContactForm.jsx
│   │   │   ├── QuoteForm.jsx
│   │   │   ├── ContactInfo.jsx
│   │   │   └── MapEmbed.jsx
│   │   │
│   │   └── faq/
│   │       ├── FAQList.jsx
│   │       ├── FAQItem.jsx
│   │       └── FAQCategory.jsx
│   │
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Services.jsx
│   │   ├── ServiceDetail.jsx
│   │   ├── Portfolio.jsx
│   │   ├── About.jsx
│   │   ├── Contact.jsx
│   │   ├── FAQ.jsx
│   │   └── NotFound.jsx
│   │
│   ├── hooks/
│   │   ├── useSupabase.js
│   │   ├── useScrollPosition.js
│   │   ├── useIntersectionObserver.js
│   │   ├── useFormValidation.js
│   │   └── useMediaQuery.js
│   │
│   ├── lib/
│   │   ├── supabase.js          # Client Supabase
│   │   ├── constants.js         # Constantes globales
│   │   └── utils.js             # Fonctions utilitaires
│   │
│   ├── services/
│   │   ├── api/
│   │   │   ├── services.api.js
│   │   │   ├── portfolio.api.js
│   │   │   ├── testimonials.api.js
│   │   │   ├── quotes.api.js
│   │   │   └── contact.api.js
│   │   └── emailService.js      # Intégration email
│   │
│   ├── store/
│   │   ├── useServicesStore.js
│   │   ├── usePortfolioStore.js
│   │   └── useUIStore.js
│   │
│   ├── styles/
│   │   ├── index.css            # Imports Tailwind + customs
│   │   └── animations.css       # Animations personnalisées
│   │
│   ├── config/
│   │   ├── theme.js             # Configuration thème (couleurs, etc.)
│   │   └── navigation.js        # Items de navigation
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── router.jsx               # Configuration React Router
│
├── .env.example
├── .env.local
├── .gitignore
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── eslint.config.js
└── README.md
```

### 2.4 Configuration fichiers essentiels

#### **vite.config.js**
```javascript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@components': path.resolve(__dirname, './src/components'),
      '@pages': path.resolve(__dirname, './src/pages'),
      '@hooks': path.resolve(__dirname, './src/hooks'),
      '@lib': path.resolve(__dirname, './src/lib'),
      '@services': path.resolve(__dirname, './src/services'),
      '@store': path.resolve(__dirname, './src/store'),
      '@assets': path.resolve(__dirname, './src/assets'),
    },
  },
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          'vendor': ['react', 'react-dom', 'react-router-dom'],
          'supabase': ['@supabase/supabase-js'],
          'ui': ['framer-motion', 'swiper'],
        },
      },
    },
  },
  server: {
    port: 3000,
    open: true,
  },
});
```

#### **tailwind.config.js** (Thème DEESSE EVENT)
```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        // Palette DEESSE EVENT
        primary: {
          50: '#f5f3ff',
          100: '#ede9fe',
          200: '#ddd6fe',
          300: '#c4b5fd',
          400: '#a78bfa',
          500: '#8b5cf6', // Base violet
          600: '#7c3aed',
          700: '#6d28d9',
          800: '#5b21b6',
          900: '#4c1d95',
          950: '#2E1A47', // Violet profond DEESSE
        },
        gold: {
          50: '#fefce8',
          100: '#fef9c3',
          200: '#fef08a',
          300: '#fde047',
          400: '#F4C430', // Or éclatant
          500: '#D4AF37', // Or classique DEESSE
          600: '#ca8a04',
          700: '#a16207',
          800: '#854d0e',
          900: '#713f12',
        },
        accent: {
          coral: '#FF6B9D',
          mint: '#4ECDC4',
        },
      },
      fontFamily: {
        heading: ['Playfair Display', 'serif'],
        body: ['Montserrat', 'sans-serif'],
      },
      fontSize: {
        'display': ['4.5rem', { lineHeight: '1', letterSpacing: '-0.02em' }],
        'h1': ['3.5rem', { lineHeight: '1.1', letterSpacing: '-0.01em' }],
        'h2': ['2.5rem', { lineHeight: '1.2' }],
        'h3': ['2rem', { lineHeight: '1.3' }],
      },
      animation: {
        'fade-in': 'fadeIn 0.5s ease-in',
        'slide-up': 'slideUp 0.6s ease-out',
        'slide-in-right': 'slideInRight 0.5s ease-out',
        'scale-in': 'scaleIn 0.4s ease-out',
        'shimmer': 'shimmer 2s infinite',
      },
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        slideUp: {
          '0%': { transform: 'translateY(30px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
        slideInRight: {
          '0%': { transform: 'translateX(-30px)', opacity: '0' },
          '100%': { transform: 'translateX(0)', opacity: '1' },
        },
        scaleIn: {
          '0%': { transform: 'scale(0.9)', opacity: '0' },
          '100%': { transform: 'scale(1)', opacity: '1' },
        },
        shimmer: {
          '0%': { backgroundPosition: '-1000px 0' },
          '100%': { backgroundPosition: '1000px 0' },
        },
      },
      backgroundImage: {
        'gradient-radial': 'radial-gradient(var(--tw-gradient-stops))',
        'gradient-gold': 'linear-gradient(135deg, #D4AF37 0%, #F4C430 100%)',
        'gradient-purple': 'linear-gradient(135deg, #2E1A47 0%, #5b21b6 100%)',
      },
      boxShadow: {
        'gold': '0 4px 20px rgba(212, 175, 55, 0.3)',
        'purple': '0 4px 20px rgba(46, 26, 71, 0.3)',
        'elegant': '0 10px 40px rgba(0, 0, 0, 0.1)',
      },
    },
  },
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/typography'),
  ],
}
```

#### **.env.example**
```bash
# Supabase
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

# Email Service (Resend ou SendGrid)
VITE_EMAIL_SERVICE_API_KEY=your_email_api_key

# Analytics (optionnel)
VITE_GA_TRACKING_ID=your_google_analytics_id

# WhatsApp
VITE_WHATSAPP_NUMBER=237655772303

# Site Config
VITE_SITE_URL=https://deesseevent.com
```

---

## 🎨 PHASE 3 : DESIGN SYSTEM & UX/UI DÉTAILLÉ

### 3.1 Palette de couleurs exacte (Extraite du branding)

**Couleurs primaires :**
```css
--violet-deesse: #2E1A47;     /* Violet profond principal */
--violet-medium: #3D2463;     /* Violet moyen */
--violet-light: #5b21b6;      /* Violet clair (hover states) */

--gold-deesse: #D4AF37;       /* Or principal */
--gold-bright: #F4C430;       /* Or éclatant (accents) */
--gold-dark: #B8941F;         /* Or foncé (textes sur fond clair) */
```

**Couleurs secondaires :**
```css
--white: #FFFFFF;
--cream: #FFF8F0;             /* Fond sections alternées */
--gray-50: #F9FAFB;
--gray-100: #F3F4F6;
--gray-800: #1F2937;
--black: #0A0A0A;
```

**Couleurs sémantiques :**
```css
--success: #10B981;
--warning: #F59E0B;
--error: #EF4444;
--info: #3B82F6;
```

### 3.2 Typographie professionnelle

**Famille de polices :**

**Headers/Titres :**
- **Playfair Display** (Serif élégant)
- Utilisation : H1, H2, logo, citations
- Poids : Regular (400), SemiBold (600), Bold (700)

**Corps de texte :**
- **Montserrat** (Sans-serif moderne)
- Utilisation : Paragraphes, boutons, navigation
- Poids : Light (300), Regular (400), Medium (500), SemiBold (600), Bold (700)

**Hiérarchie typographique :**
```css
/* Desktop */
Display (Hero): 72px / 4.5rem - Playfair Display Bold
H1: 56px / 3.5rem - Playfair Display Bold
H2: 40px / 2.5rem - Playfair Display SemiBold
H3: 32px / 2rem - Playfair Display SemiBold
H4: 24px / 1.5rem - Montserrat SemiBold
Body Large: 18px / 1.125rem - Montserrat Regular
Body: 16px / 1rem - Montserrat Regular
Small: 14px / 0.875rem - Montserrat Regular

/* Mobile */
Display: 48px / 3rem
H1: 36px / 2.25rem
H2: 28px / 1.75rem
H3: 24px / 1.5rem
H4: 20px / 1.25rem
Body: 16px / 1rem
```

### 3.3 Composants UI principaux

#### **Boutons (Design system)**

**Button Primary (CTA principal)**
```jsx
// src/components/common/Button.jsx
<button className="
  bg-gradient-gold 
  text-primary-950 
  font-semibold 
  px-8 py-4 
  rounded-full 
  shadow-gold 
  hover:shadow-xl 
  hover:scale-105 
  transition-all 
  duration-300
">
  Demander un devis
</button>
```

**Button Secondary**
```jsx
<button className="
  bg-transparent 
  border-2 
  border-gold-500 
  text-gold-500 
  font-semibold 
  px-8 py-4 
  rounded-full 
  hover:bg-gold-500 
  hover:text-primary-950 
  transition-all 
  duration-300
">
  Voir nos réalisations
</button>
```

**WhatsApp Button (Flottant)**
```jsx
<a 
  href="https://wa.me/237655772303?text=Bonjour%2C%20je%20souhaite%20des%20informations%20sur%20vos%20services"
  className="
    fixed 
    bottom-6 
    right-6 
    z-50 
    bg-green-500 
    text-white 
    p-4 
    rounded-full 
    shadow-2xl 
    hover:scale-110 
    transition-transform 
    duration-300
    animate-pulse
  "
>
  <WhatsAppIcon size={32} />
</a>
```

#### **Cards**

**Service Card**
```jsx
<div className="
  group
  bg-white 
  rounded-2xl 
  overflow-hidden 
  shadow-elegant 
  hover:shadow-2xl 
  hover:-translate-y-2 
  transition-all 
  duration-500
">
  <div className="relative h-64 overflow-hidden">
    <img 
      src={service.image} 
      alt={service.title}
      className="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700"
    />
    <div className="absolute inset-0 bg-gradient-to-t from-primary-950/80 to-transparent" />
  </div>
  
  <div className="p-6">
    <div className="w-12 h-12 bg-gradient-gold rounded-full flex items-center justify-center mb-4">
      <ServiceIcon className="text-primary-950" />
    </div>
    
    <h3 className="font-heading text-2xl text-primary-950 mb-3">
      {service.title}
    </h3>
    
    <p className="text-gray-600 mb-4 line-clamp-3">
      {service.description}
    </p>
    
    <div className="flex items-center justify-between">
      <span className="text-gold-500 font-semibold">
        À partir de {service.priceStarting} FCFA
      </span>
      <button className="text-primary-600 hover:text-gold-500 transition-colors">
        En savoir plus →
      </button>
    </div>
  </div>
</div>
```

### 3.4 Pages UX détaillées

#### **PAGE D'ACCUEIL - Wireframe annoté**

```
┌─────────────────────────────────────────────┐
│ HEADER (Fixed, transparent → solid on scroll)│
│ Logo [DS] - Nav links - Contact/Devis       │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│ HERO SECTION (Fullscreen, video background) │
│                                              │
│     [Video événement luxueux en loop]       │
│           Overlay violet 40%                 │
│                                              │
│  "Transformez vos rêves en                  │
│   souvenirs inoubliables"                   │
│        (Display font, gold)                  │
│                                              │
│  Organisation d'événements premium          │
│        à Yaoundé et environs                 │
│                                              │
│  [Demander un devis] [Nos réalisations]     │
│                                              │
│  ↓ Scroll indicator (animated)              │
└─────────────────────────────────────────────┘

... (Etc, voir la suite dans les wireframes détaillés)
```

## 🚀 PHASE 4 : DÉVELOPPEMENT ÉTAPE PAR ÉTAPE

### 4.1 Setup initial du projet

**Étape 1 : Créer le projet Vite + React**
```bash
npm create vite@latest deesse-event -- --template react
cd deesse-event
npm install
```

**Étape 2 : Installer dépendances**
```bash
# Core dependencies
npm install react-router-dom @supabase/supabase-js

# UI/UX libraries
npm install framer-motion swiper react-intersection-observer

# Form handling
npm install react-hook-form @hookform/resolvers zod

# State management
npm install zustand

# Utilities
npm install date-fns react-hot-toast clsx

# Development
npm install -D tailwindcss postcss autoprefixer
npm install -D @tailwindcss/forms @tailwindcss/typography
npm install -D eslint prettier eslint-config-prettier
```

**Étape 3 : Configuration Tailwind**
```bash
npx tailwindcss init -p
```
→ Utiliser la config fournie précédemment

**Étape 4 : Setup Supabase**

1. Créer compte sur supabase.com
2. Créer nouveau projet "deesse-event"
3. Copier URL + Anon Key
4. Créer `.env.local`
5. Créer `/src/lib/supabase.js`
6. Exécuter le schéma SQL dans Supabase Dashboard > SQL Editor

### 4.2 Développement composants de base (Détails dans les sections précédentes)

... (Etc, voir les détails dans le plan global)

## 📱 PHASE 5 : OPTIMISATION MOBILE & PERFORMANCE

- Mobile-first approach
- Images lazy loading
- Code splitting par route
- Image optimization (WebP)

## 🔍 PHASE 6 : SEO & ANALYTICS

- SEO On-Page avec React Helmet Async
- Structured Data (JSON-LD)
- Google Analytics 4 integration
- Mots-clés SEO locaux (Cameroun)

## 🚢 PHASE 7 : DÉPLOIEMENT & MISE EN LIGNE

- Déploiement sur VERCEL
- Configuration domaine personnalisé (deesseevent.com)
- Supabase Edge Functions pour emails

## ✅ PHASE 8 : CHECKLIST FINALE PRÉ-LANCEMENT

- Check contenu
- Check fonctionnalités
- Check Responsive & Performance
- Check SEO
- Check Sécurité

## 📈 PHASE 9 : STRATÉGIE MARKETING POST-LANCEMENT (Cameroun)

- Lancement local explosif
- Acquisition trafic massif (Ads)
- Conversion & autorité
- Croissance 6-12 mois
