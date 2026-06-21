# Design System - MailRT

## Visión General
**MailRT** es una aplicación web para procesar colas de correos. El diseño es sobrio, coherente y profesional, utilizando PrimeNG como base de componentes y TailwindCSS para un control estricto del espaciado y layout.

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
- Paleta de colores limitada y bien definida

---

## 2. Paleta de Colores

Usamos el tema predeterminado de PrimeNG (Lara Light/Dark) con estos colores principales:

| Uso | Color | Hex | TailwindCSS |
|-----|-------|-----|------------|
| Primario (Acciones) | Azul | `#3B82F6` | `blue-500` |
| Éxito | Verde | `#10B981` | `emerald-500` |
| Advertencia | Ámbar | `#F59E0B` | `amber-500` |
| Error/Destrucción | Rojo | `#EF4444` | `red-500` |
| Información | Cian | `#06B6D4` | `cyan-500` |
| Fondo | Blanco/Gris claro | `#FFFFFF` / `#F9FAFB` | `white` / `gray-50` |
| Borde | Gris | `#E5E7EB` | `gray-200` |
| Texto Principal | Gris oscuro | `#111827` | `gray-900` |
| Texto Secundario | Gris | `#6B7280` | `gray-500` |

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

#### Primario (Acciones principales)
```html
<p-button 
  label="Guardar" 
  icon="pi pi-save" 
  class="p-button-primary"
  [disabled]="false">
</p-button>
```
- Color: Azul (`#3B82F6`)
- Padding: `12px 24px`
- Border Radius: `6px`
- Estado hover: Azul más oscuro
- Estado disabled: Gris con opacidad

#### Secundario (Acciones menos críticas)
```html
<p-button 
  label="Cancelar" 
  class="p-button-secondary"
  [outlined]="true">
</p-button>
```
- Color: Contorno gris
- Fondo: Transparente
- Hover: Fondo gris claro

#### Peligro/Destrucción
```html
<p-button 
  label="Eliminar" 
  icon="pi pi-trash"
  class="p-button-danger"
  severity="danger">
</p-button>
```
- Color: Rojo (`#EF4444`)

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

- Fondo: Blanco
- Borde: 1px gris-200
- Sombra: Minimal (`shadow-sm`)
- Padding interior: `24px` (m-6)
- Border Radius: `8px` (rounded-lg)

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

- Header: Fondo gris-100, texto bold
- Filas alternas: Blanco / Gris-50
- Hover: Fondo azul-50
- Padding celdas: `12px 16px`
- Separadores: Gris-200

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

- Label: Gris-900, font-medium, 12px
- Espaciado entre campos: 24px (space-y-6)
- Input Height: `40px`
- Input Padding: `12px 16px`
- Border: 1px gris-300
- Focus: Borde azul-500

### 5.5 Estados (Badges/Tags)

```html
<p-tag value="Pendiente" severity="warning" class="m-1"></p-tag>
<p-tag value="Enviado" severity="success" class="m-1"></p-tag>
<p-tag value="Error" severity="danger" class="m-1"></p-tag>
<p-tag value="Procesando" severity="info" class="m-1"></p-tag>
```

| Estado | Color | Usar para |
|--------|-------|-----------|
| `success` | Verde | Correos enviados, procesado |
| `warning` | Ámbar | Correos pendientes, cola |
| `danger` | Rojo | Errores, fallos |
| `info` | Cian | Información, procesando |
| `secondary` | Gris | Archivado, inactivo |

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

### 6.2 Header de Pantalla

```html
<div class="mb-8">
  <h1 class="text-3xl font-bold text-gray-900 mb-2">Gestión de Correos</h1>
  <p class="text-gray-600">Monitorea y procesa tu cola de envíos</p>
</div>
```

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

Usar el tema **Lara Light** (predeterminado) con esta configuración:

```json
{
  "primeng": {
    "theme": "lara-light-blue",
    "ripple": true
  }
}
```

**Alternativa oscura disponible:** `lara-dark-blue` (mantiene coherencia)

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
- Resumen de estadísticas (cards con números)
- Gráfico de cola (últimas 24h)
- Tabla de correos recientes
- Indicadores de estado en tiempo real

### 10.2 Cola de Correos
- Tabla principal con filtros
- Estados: Pendiente, Procesando, Enviado, Error
- Acciones: Ver detalles, reintentar, eliminar
- Paginación configurable

### 10.3 Detalles del Correo
- Encabezados (De, Para, Asunto)
- Preview del cuerpo (HTML seguro)
- Historial de intentos
- Logs de error (si aplica)

### 10.4 Configuración
- Ajustes de cola
- Credenciales SMTP
- Plantillas de correos
- Logs y auditoría

---

## 11. Reglas de Coherencia

✅ **HACER:**
- Usar espacios múltiplos de 4px
- Botones con altura mínima 40px
- Máximo 3 botones por fila
- Títulos con margen inferior consistente
- Cards con sombra suave y borde

❌ **NO HACER:**
- Colores ad-hoc fuera de la paleta
- Spacing arbitrario
- Mezclar estilos de botones
- Bordes de espesores diferentes
- Fuentes de tamaño inconsistente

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
          [text]="true" 
          [rounded]="true">
        </p-button>
        <p-button 
          label="Reintentar" 
          icon="pi pi-refresh" 
          (onClick)="onRetry()"
          [text]="true" 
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
      'PENDIENTE': 'warning',
      'PROCESANDO': 'info',
      'ENVIADO': 'success',
      'ERROR': 'danger'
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
        'primary': '#3B82F6',
        'success': '#10B981',
        'warning': '#F59E0B',
        'danger': '#EF4444',
        'info': '#06B6D4',
      }
    }
  },
  plugins: [
    require('tailwindcss-primeui')
  ]
}
```

---

## 14. Checklist para Diseñador

- [ ] Todos los botones usan altura mínima de 40px
- [ ] Espacios entre elementos son múltiplos de 4px
- [ ] Colores usan solo la paleta definida
- [ ] Cards tienen borde gris-200 y sombra suave
- [ ] Tipografía sigue la tabla especificada
- [ ] Estados (success/warning/danger) son coherentes
- [ ] Formularios tienen 24px de espaciado vertical
- [ ] Responsive design en 3 breakpoints (mobile/tablet/desktop)
- [ ] Consistencia entre pantallas principales

---

**Versión:** 1.0  
**Fecha:** 2026-06-21  
**Framework:** Angular 21 + PrimeNG 21 + TailwindCSS 4
