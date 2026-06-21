# Design System - MailRT

## Visión General
**MailRT** es una aplicación web para procesar colas de correos. El diseño es sobrio, coherente y profesional, con inspiración en el tema predeterminado de PrimeNG, utilizando una paleta de colores corporativa personalizada y TailwindCSS para un control estricto del espaciado y layout.

---

## 1. Principios de Diseño

### DRY (Don't Repeat Yourself)
- Reutilizar componentes base de PrimeNG sin personalización excesiva
- Crear variables CSS globales para colores, espacios y tipografía
- Usar clases TailwindCSS predefinidas en lugar de estilos inline
- Componentes reusables para patrones comunes (cards, filtros, tablas)

### Coherencia
- Margen uniforme entre elementos: espacios múltiplos de 4px (4, 8, 12, 16, 24, 32px)
- Botones con tamaño y espaciado consistente en todas las pantallas
- Alineación vertical y horizontal predecible
- Paleta de colores corporativa limitada y bien definida

---

## 2. Paleta de Colores Corporativa

### Colores Base

| Nombre | Hex | RGB | Uso | Clase Tailwind |
|--------|-----|-----|-----|----------------|
| **Negro Corporativo** | `#030606` | 3, 6, 6 | Texto principal, bordes oscuros | `text-gray-900` |
| **Rojo Corporativo** | `#D9141F` | 217, 20, 31 | Errores, destrucción, alertas críticas | `red-600` |
| **Marrón Natural** | `#8E704F` | 142, 112, 79 | Secundario, accents naturales | `amber-700` |
| **Cian Turquesa 1** | `#08A8C8` | 8, 168, 200 | **DOMINANTE** - Acciones principales, links | `cyan-500` |
| **Cian Turquesa 2** | `#03ABC1` | 3, 171, 193 | Hover del cian dominante, secundario | `cyan-600` |
| **Oro/Amber** | `#F5AF21` | 245, 175, 33 | Advertencias, información importante | `amber-400` |

### Sistema de Colores Extendido

| Propósito | Color | Hex | Notas |
|-----------|-------|-----|-------|
| **Primario (Dominante)** | Cian Turquesa | `#08A8C8` | Botones principales, links activos, enfoque |
| **Primario Hover** | Cian Oscuro | `#03ABC1` | Estado hover del botón primario |
| **Error/Peligro** | Rojo Corporativo | `#D9141F` | Eliminar, errores, estados críticos |
| **Advertencia** | Oro/Amber | `#F5AF21` | Pendiente, en progreso, atención requerida |
| **Éxito** | Verde PrimeNG | `#10B981` | Enviado, completado, procesado correctamente |
| **Info/Información** | Cian Claro | `#67E8F9` | Información adicional, tooltips |
| **Texto Principal** | Negro Corporativo | `#030606` | Párrafos, labels, headings |
| **Texto Secundario** | Gris | `#6B7280` | Helper text, descripciones |
| **Fondo Primario** | Blanco | `#FFFFFF` | Fondo principal de cards y contenido |
| **Fondo Secundario** | Gris Claro | `#F9FAFB` | Fondo alterno, secciones |
| **Borde** | Gris Claro | `#E5E7EB` | Separadores, bordes de componentes |
| **Borde Oscuro** | Gris Medio | `#D1D5DB` | Bordes destacados, inputs enfocados |

---

## 3. Tipografía

| Elemento | Familia | Tamaño | Peso | LineHeight |
|----------|---------|--------|------|-----------|
| **Headings H1** | System font | 32px | 700 | 40px |
| **Headings H2** | System font | 28px | 700 | 36px |
| **Headings H3** | System font | 24px | 600 | 32px |
| **Body/Párrafo** | System font | 14px | 400 | 21px |
| **Small/Helper** | System font | 12px | 400 | 18px |
| **Button** | System font | 14px | 600 | 20px |

---

## 4. Espaciado (Margin & Padding)

Basado en escala de 4px:

| Clase | Valor | Uso |
|-------|-------|-----|
| `xs` | 4px | Espaciado mínimo entre elementos muy cercanos |
| `sm` | 8px | Espaciado dentro de componentes |
| `md` | 12px | Espaciado estándar entre elementos |
| `lg` | 16px | Espaciado entre secciones principales |
| `xl` | 24px | Espaciado entre bloques grandes |
| `2xl` | 32px | Espaciado entre pantallas/layouts |

**Aplicación en TailwindCSS:**
```html
<!-- Margin -->
<div class="m-4 mt-8 mb-12 mx-6">

<!-- Padding -->
<div class="p-4 px-6 py-3">

<!-- Equivalentes: m-1=4px, m-2=8px, m-3=12px, m-4=16px, m-6=24px, m-8=32px -->
```

---

## 5. Componentes Base

### 5.1 Botones

#### Primario (Acciones principales) - Cian Dominante
```html
<p-button 
  label="Guardar" 
  icon="pi pi-save" 
  class="p-button-primary"
  [disabled]="false">
</p-button>
```
- Color: Cian Dominante (`#08A8C8`)
- Color Hover: Cian Oscuro (`#03ABC1`)
- Padding: `12px 24px`
- Border Radius: `6px`
- Texto: Blanco
- Estado disabled: Gris con opacidad

#### Secundario (Acciones menos críticas)
```html
<p-button 
  label="Cancelar" 
  class="p-button-secondary"
  [outlined]="true">
</p-button>
```
- Color Borde: Gris-300
- Color Texto: Negro Corporativo (`#030606`)
- Fondo: Transparente
- Hover: Fondo gris claro

#### Terciario (Marrón Natural)
```html
<p-button 
  label="Ver detalles" 
  class="p-button-info"
  [text]="true">
</p-button>
```
- Color: Marrón Natural (`#8E704F`)
- Fondo: Transparente
- Hover: Fondo marrón muy claro

#### Peligro/Destrucción (Rojo Corporativo)
```html
<p-button 
  label="Eliminar" 
  icon="pi pi-trash"
  class="p-button-danger"
  severity="danger">
</p-button>
```
- Color: Rojo Corporativo (`#D9141F`)

#### Advertencia (Oro/Amber)
```html
<p-button 
  label="Reintentar" 
  icon="pi pi-refresh"
  class="p-button-warning"
  severity="warning">
</p-button>
```
- Color: Oro/Amber (`#F5AF21`)

#### Tamaños Consistentes
- **p**: `12px 24px` (estándar)
- **sm**: `8px 16px` (compacto)
- **lg**: `16px 32px` (prominente)

### 5.2 Cards

```html
<div class="bg-white rounded-lg shadow-sm border border-gray-200 p-6">
  <h3 class="text-lg font-semibold text-gray-900 mb-4">Título</h3>
  <p class="text-sm text-gray-600">Contenido</p>
</div>
```

- Fondo: Blanco (`#FFFFFF`)
- Borde: 1px gris-200
- Sombra: Minimal (`shadow-sm`)
- Padding interior: `24px` (p-6)
- Border Radius: `8px` (rounded-lg)
- Hover: Incremento sutil de sombra

### 5.3 Tablas (DataTable)

```html
<p-datatable 
  [value]="correos" 
  [paginator]="true" 
  [rows]="10"
  [rowsPerPageOptions]="[5,10,20,50]"
  responsiveLayout="scroll"
  class="p-datatable-striped">
  
  <p-column field="id" header="ID" [style]="{'width':'80px'}"></p-column>
  <p-column field="destinatario" header="Destinatario"></p-column>
  <p-column field="estado" header="Estado">
    <ng-template let-row="rowData">
      <p-tag [value]="row.estado" [severity]="getSeverity(row.estado)"></p-tag>
    </ng-template>
  </p-column>
  
</p-datatable>
```

- Header: Fondo gris-100, texto bold, texto negro corporativo
- Filas alternas: Blanco / Gris-50
- Hover: Fondo cian muy claro
- Padding celdas: `12px 16px`
- Separadores: Gris-200
- Bordes: Gris-200

### 5.4 Formularios

```html
<form class="space-y-6">
  
  <div>
    <label class="block text-sm font-medium text-gray-900 mb-2">
      Email
    </label>
    <input 
      type="email" 
      pInputText 
      class="w-full p-3 border border-gray-300 rounded-lg"
      placeholder="correo@ejemplo.com">
  </div>

  <div>
    <label class="block text-sm font-medium text-gray-900 mb-2">
      Asunto
    </label>
    <p-dropdown 
      [options]="asuntos" 
      optionLabel="label"
      class="w-full">
    </p-dropdown>
  </div>

</form>
```

- Label: Negro Corporativo (`#030606`), font-medium, 12px
- Espaciado entre campos: 24px (space-y-6)
- Input Height: `40px`
- Input Padding: `12px 16px`
- Border: 1px gris-300
- Focus Border: Cian Dominante (`#08A8C8`)
- Focus Shadow: Cian suave

### 5.5 Estados (Badges/Tags)

```html
<p-tag value="Pendiente" severity="warning" class="m-1"></p-tag>
<p-tag value="Enviado" severity="success" class="m-1"></p-tag>
<p-tag value="Error" severity="danger" class="m-1"></p-tag>
<p-tag value="Procesando" severity="info" class="m-1"></p-tag>
```

| Estado | Color | Hex | Usar para |
|--------|-------|-----|-----------|
| `success` | Verde | `#10B981` | Correos enviados, procesado |
| `warning` | Oro/Amber | `#F5AF21` | Correos pendientes, cola |
| `danger` | Rojo Corporativo | `#D9141F` | Errores, fallos críticos |
| `info` | Cian Claro | `#67E8F9` | Información, procesando |
| `secondary` | Gris | `#6B7280` | Archivado, inactivo |

---

## 6. Layouts Típicos

### 6.1 Estructura Principal

```html
<div class="flex min-h-screen bg-gray-50">
  
  <!-- Sidebar (opcional) -->
  <aside class="w-64 bg-white border-r border-gray-200 p-6">
    <!-- Navegación -->
  </aside>
  
  <!-- Main Content -->
  <main class="flex-1 p-8">
    <div class="max-w-7xl mx-auto">
      <!-- Contenido -->
    </div>
  </main>

</div>
```

**Espaciado:**
- Padding principal: `32px` (p-8)
- Max-width: `7xl` (80rem)
- Gap entre componentes: `24px` (space-y-6)
- Fondo: Gris claro (`#F9FAFB`)

### 6.2 Header de Pantalla

```html
<div class="mb-8">
  <h1 class="text-3xl font-bold text-gray-900 mb-2">Gestión de Correos</h1>
  <p class="text-gray-600">Monitorea y procesa tu cola de envíos</p>
</div>
```

- Título: Negro Corporativo, font-bold, 32px
- Subtítulo: Gris-600, 14px

### 6.3 Toolbar/Acciones

```html
<div class="bg-white rounded-lg shadow-sm border border-gray-200 p-4 mb-6 flex items-center justify-between gap-4">
  
  <!-- Filtros -->
  <div class="flex gap-3">
    <p-dropdown [options]="estados" placeholder="Estado"></p-dropdown>
    <p-inputGroup>
      <input pInputText type="text" placeholder="Buscar...">
      <p-button icon="pi pi-search"></p-button>
    </p-inputGroup>
  </div>
  
  <!-- Acciones -->
  <div class="flex gap-2">
    <p-button label="Exportar" icon="pi pi-download" [text]="true"></p-button>
    <p-button label="Nuevo" icon="pi pi-plus"></p-button>
  </div>
  
</div>
```

**Espaciado:**
- Padding: `16px` (p-4)
- Gap entre elementos: `12px` (gap-3)
- Margen inferior: `24px` (mb-6)

---

## 7. Temas PrimeNG

Usar el tema **Lara Light Blue** (predeterminado) personalizado con la paleta corporativa:

```json
{
  "primeng": {
    "theme": "lara-light-blue",
    "ripple": true
  }
}
```

**Personalización de Variables CSS** (en `global.css`):

```css
/* Colores Corporativos */
:root {
  --primary-color: #08A8C8;           /* Cian Dominante */
  --primary-dark: #03ABC1;            /* Cian Oscuro - Hover */
  --danger-color: #D9141F;            /* Rojo Corporativo */
  --warning-color: #F5AF21;           /* Oro/Amber */
  --success-color: #10B981;           /* Verde */
  --info-color: #67E8F9;              /* Cian Claro */
  --neutral-color: #8E704F;           /* Marrón Natural */
  
  --text-color: #030606;              /* Negro Corporativo */
  --text-color-secondary: #6B7280;    /* Gris */
  
  --surface-ground: #FFFFFF;          /* Blanco */
  --surface-section: #F9FAFB;         /* Gris Claro */
  --surface-border: #E5E7EB;          /* Borde Gris */
  --surface-hover: #F3F4F6;           /* Hover Gris */
  
  --border-radius: 0.375rem;          /* 6px */
  --border-radius-lg: 0.5rem;         /* 8px */
}
```

---

## 8. Iconografía

Usar **PrimeIcons** (incluido en PrimeNG):

| Contexto | Icono | Código |
|----------|-------|--------|
| Guardar | 💾 | `pi pi-save` |
| Eliminar | 🗑️ | `pi pi-trash` |
| Editar | ✏️ | `pi pi-pencil` |
| Agregar | ➕ | `pi pi-plus` |
| Buscar | 🔍 | `pi pi-search` |
| Descargar | ⬇️ | `pi pi-download` |
| Recargar | 🔄 | `pi pi-refresh` |
| Configuración | ⚙️ | `pi pi-cog` |
| Info | ⓘ | `pi pi-info-circle` |
| Éxito | ✅ | `pi pi-check-circle` |
| Error | ❌ | `pi pi-times-circle` |
| Advertencia | ⚠️ | `pi pi-exclamation-triangle` |
| Enviar | ✉️ | `pi pi-envelope` |
| Reloj | 🕐 | `pi pi-clock` |

---

## 9. Responsive Design

### Breakpoints (TailwindCSS)

```
sm: 640px
md: 768px
lg: 1024px
xl: 1280px
2xl: 1536px
```

### Reglas Generales

- **Mobile (<640px):** Stack vertical, padding `16px` (p-4), botones full-width
- **Tablet (640-1024px):** Dos columnas cuando sea posible
- **Desktop (>1024px):** Layouts multi-columna, sidebar visible

**Ejemplo:**
```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  <!-- Cards responsivas -->
</div>
```

---

## 10. Temas de Pantallas MailRT

### 10.1 Dashboard
- Resumen de estadísticas (cards con números en cian dominante)
- Gráfico de cola (últimas 24h)
- Tabla de correos recientes
- Indicadores de estado en tiempo real
- Colores de indicadores: Verde (enviado), Amarillo (pendiente), Rojo (error)

### 10.2 Cola de Correos
- Tabla principal con filtros
- Estados: Pendiente (amarillo), Procesando (cian claro), Enviado (verde), Error (rojo)
- Acciones: Ver detalles, reintentar, eliminar
- Paginación configurable
- Barra de herramientas con botón primario cian

### 10.3 Detalles del Correo
- Encabezados (De, Para, Asunto)
- Preview del cuerpo (HTML seguro)
- Historial de intentos con timeline
- Logs de error (si aplica)
- Botones de acción en cian dominante

### 10.4 Configuración
- Ajustes de cola
- Credenciales SMTP
- Plantillas de correos
- Logs y auditoría
- Formularios consistentes con focus en cian

---

## 11. Reglas de Coherencia

✅ **HACER:**
- Usar espacios múltiplos de 4px
- Botones con altura mínima 40px
- Máximo 3 botones principales por fila
- Títulos con margen inferior consistente (mb-4)
- Cards con sombra suave y borde gris-200
- Color primario: Cian Dominante (`#08A8C8`) para acciones principales
- Colores corporativos para estados específicos
- Tipografía consistente según tabla

❌ **NO HACER:**
- Colores ad-hoc fuera de la paleta corporativa
- Spacing arbitrario
- Mezclar estilos de botones
- Bordes de espesores diferentes
- Fuentes de tamaño inconsistente
- Usar cian para advertencias (usar oro/amber)
- Overrides de estilos PrimeNG sin documentar

---

## 12. Ejemplo de Componente Reutilizable (Angular)

```typescript
// shared/components/email-card.component.ts
import { Component, Input } from '@angular/core';

@Component({
  selector: 'app-email-card',
  template: `
    <div class="bg-white rounded-lg shadow-sm border border-gray-200 p-6 hover:shadow-md transition-shadow">
      <div class="flex justify-between items-start mb-4">
        <div>
          <h3 class="text-base font-semibold text-gray-900">{{ email.asunto }}</h3>
          <p class="text-sm text-gray-600 mt-1">{{ email.destinatario }}</p>
        </div>
        <p-tag [value]="email.estado" [severity]="getSeverity(email.estado)"></p-tag>
      </div>
      
      <div class="flex gap-2 mt-4">
        <p-button 
          label="Ver" 
          icon="pi pi-eye" 
          (onClick)="onView()"
          styleClass="p-button-primary p-button-sm"
          [rounded]="true">
        </p-button>
        <p-button 
          label="Reintentar" 
          icon="pi pi-refresh" 
          (onClick)="onRetry()"
          severity="warning"
          [rounded]="true"
          *ngIf="email.estado === 'ERROR'">
        </p-button>
      </div>
    </div>
  `,
  styles: []
})
export class EmailCardComponent {
  @Input() email: any;
  
  getSeverity(estado: string) {
    const map: any = {
      'PENDIENTE': 'warning',      // Oro/Amber
      'PROCESANDO': 'info',        // Cian Claro
      'ENVIADO': 'success',        // Verde
      'ERROR': 'danger'            // Rojo Corporativo
    };
    return map[estado] || 'secondary';
  }
  
  onView() { /* ... */ }
  onRetry() { /* ... */ }
}
```

---

## 13. Archivo tailwind.config.js

```javascript
export default {
  content: [
    "./src/**/*.{html,ts}",
    "node_modules/primeng/**/*.{js,ts}"
  ],
  theme: {
    extend: {
      spacing: {
        'xs': '4px',
        'sm': '8px',
        'md': '12px',
        'lg': '16px',
        'xl': '24px',
        '2xl': '32px',
      },
      colors: {
        'primary-cyan': '#08A8C8',
        'primary-cyan-dark': '#03ABC1',
        'danger-red': '#D9141F',
        'warning-amber': '#F5AF21',
        'neutral-brown': '#8E704F',
        'text-dark': '#030606',
      }
    }
  },
  plugins: [
    require('tailwindcss-primeui')
  ]
}
```

---

## 14. Archivo styles.css Global

```css
/* Importar tema PrimeNG */
@import 'primeng/resources/themes/lara-light-blue/theme.css';
@import 'primeng/resources/primeng.css';
@import 'primeicons/primeicons.css';

/* Variables Corporativas */
:root {
  --primary-color: #08A8C8;
  --primary-dark: #03ABC1;
  --danger-color: #D9141F;
  --warning-color: #F5AF21;
  --success-color: #10B981;
  --info-color: #67E8F9;
  --neutral-color: #8E704F;
  
  --text-color: #030606;
  --text-color-secondary: #6B7280;
  
  --surface-ground: #FFFFFF;
  --surface-section: #F9FAFB;
  --surface-border: #E5E7EB;
  --surface-hover: #F3F4F6;
  
  --shadow-color: rgba(0, 0, 0, 0.1);
}

/* Override PrimeNG con colores corporativos */
.p-button-primary {
  background-color: var(--primary-color) !important;
  border-color: var(--primary-color) !important;
}

.p-button-primary:hover {
  background-color: var(--primary-dark) !important;
  border-color: var(--primary-dark) !important;
}

.p-inputtext:focus {
  border-color: var(--primary-color) !important;
  box-shadow: 0 0 0 0.2rem rgba(8, 168, 200, 0.25) !important;
}

/* Tipografía Global */
body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  color: var(--text-color);
  background-color: var(--surface-section);
}

h1 { font-size: 32px; font-weight: 700; line-height: 40px; }
h2 { font-size: 28px; font-weight: 700; line-height: 36px; }
h3 { font-size: 24px; font-weight: 600; line-height: 32px; }
p { font-size: 14px; font-weight: 400; line-height: 21px; }
.text-sm { font-size: 12px; font-weight: 400; line-height: 18px; }

/* Espaciado Consistente */
.space-y-4 > * + * { margin-top: 16px; }
.space-y-6 > * + * { margin-top: 24px; }

/* Cards Estándar */
.card {
  background-color: var(--surface-ground);
  border: 1px solid var(--surface-border);
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 1px 3px var(--shadow-color);
  transition: box-shadow 0.3s ease;
}

.card:hover {
  box-shadow: 0 4px 6px var(--shadow-color);
}
```

---

## 15. Checklist para Diseñador

- [ ] Todos los botones primarios usan Cian Dominante (#08A8C8)
- [ ] Botones de advertencia usan Oro/Amber (#F5AF21)
- [ ] Botones de error usan Rojo Corporativo (#D9141F)
- [ ] Todos los botones tienen altura mínima de 40px
- [ ] Espacios entre elementos son múltiplos de 4px
- [ ] Colores usan SOLO la paleta corporativa definida
- [ ] Cards tienen borde gris-200 y sombra suave
- [ ] Tipografía sigue la tabla especificada
- [ ] Estados (success/warning/danger) son coherentes
- [ ] Formularios tienen 24px de espaciado vertical
- [ ] Inputs tienen focus en Cian Dominante
- [ ] Responsive design en 3 breakpoints (mobile/tablet/desktop)
- [ ] Consistencia entre pantallas principales
- [ ] Tema PrimeNG Lara Light Blue aplicado
- [ ] Paleta corporativa aplicada en global.css

---

**Versión:** 2.0  
**Fecha:** 2026-06-21  
**Framework:** Angular 21 + PrimeNG 21 + TailwindCSS 4  
**Paleta:** Corporativa Personalizada  
**Inspiración:** PrimeNG Lara Light Blue Theme

---

## Resumen Visual de Colores

```
🎨 COLORES CORPORATIVOS:

Primario Dominante:  🔵 #08A8C8  (Cian Turquesa)
Primario Hover:      🔵 #03ABC1  (Cian Oscuro)
Error/Peligro:       🔴 #D9141F  (Rojo Corporativo)
Advertencia:         🟡 #F5AF21  (Oro/Amber)
Éxito:               🟢 #10B981  (Verde)
Información:         🟦 #67E8F9  (Cian Claro)
Neutral/Secundario:  🟫 #8E704F  (Marrón Natural)
Texto Principal:     ⬛ #030606  (Negro Corporativo)
Texto Secundario:    ⚫ #6B7280  (Gris)
Fondo Claro:         ⚪ #FFFFFF  (Blanco)
Fondo Sección:       🩶 #F9FAFB  (Gris Claro)
Borde:               🩶 #E5E7EB  (Gris Borde)
```
