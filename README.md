# 🗺️ Laravel Maps App

Aplicação web construída com **Laravel** que permite cadastrar, editar, visualizar e excluir locais em um mapa interativo utilizando **Leaflet.js**.  


---

## 🔧 Funcionalidades

- 📍 Visualizar localizações no mapa com popup informativo
- ➕ Adicionar novos locais clicando no mapa
- ✏️ Editar informações e coordenadas de locais existentes
- 🗑️ Excluir locais com confirmação
- 🗃️ Categorizar locais por tipo (Restaurante, Parque, Hotel, etc.)
- 🔍 Buscar endereços usando **Leaflet Control Geocoder**

---

## ⚙️ Tecnologias Utilizadas

- [Laravel 10+](https://laravel.com/)
- [Leaflet.js](https://leafletjs.com/)
- [Leaflet Control Geocoder](https://github.com/perliedman/leaflet-control-geocoder)
- [Bootstrap 5](https://getbootstrap.com/)
- [Font Awesome](https://fontawesome.com/)

---

## 🚀 Instalação

### 1. Clonar o repositório
```bash
git clone https://github.com/gabriel-ortolani/laravel-maps-app.git
cd laravel-maps-app
```
### 2. Instalar dependências
```bash
composer install
npm install && npm run dev
```

### 3. configurar variaveis do ambiente
```bash
cp .env.example .env
php artisan key:generate
```

### 4. Rodar as migrations
```bash
php artisan migrate
```

### 5. Iniciar o servidor
```bash
php artisan serve
```