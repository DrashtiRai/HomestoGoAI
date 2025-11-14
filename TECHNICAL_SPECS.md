# HomesToGo AI - Technical Specifications

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        USER INTERFACE                        │
│  (Gradio Web App / Mobile App / Desktop Application)       │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                    INPUT PROCESSING                          │
│  • Photo Upload Handler                                      │
│  • Style Preference Parser                                   │
│  • Budget Parameter Validator                                │
│  • Floor Plan Analyzer                                       │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                      AI ENGINE                               │
│  • Stable Diffusion XL                                       │
│  • SDXL Turbo                                                │
│  • InstructPix2Pix                                          │
│  • Room Detection Model                                      │
│  • Furniture Identification                                  │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                  VENDOR INTEGRATION                          │
│  • Furniture Catalog APIs                                    │
│  • Inventory Management                                      │
│  • Pricing Engine                                            │
│  • Shipping Calculator                                       │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                     OUTPUT LAYER                             │
│  • 3D Render Generator                                       │
│  • Interactive Product Links                                 │
│  • Shopping Cart System                                      │
│  • STL File Exporter                                        │
└─────────────────────────────────────────────────────────────┘
```

---

## Development Environment

### Primary Platforms
- **HP AI Studio**: Main development environment with GPU acceleration
- **NVIDIA AI Studio**: Alternative GPU-accelerated platform
- **Local Development**: Python notebook environment

### System Requirements
- CUDA-compatible GPU (for model inference)
- 16GB+ RAM recommended
- 50GB+ storage for models and datasets
- Python 3.8+ environment

---

## AI Models & Parameters

### Stable Diffusion XL (SDXL)

**Model**: `stabilityai/stable-diffusion-xl-base-1.0`

**Key Parameters:**
```python
strength = 0.95  # High strength for complete room regeneration
guidance_scale = 7.5
num_inference_steps = 50
negative_prompt = "blurry, distorted, low quality, artifacts"
```

**Purpose**: Complete room transformation with furniture placement

**Why High Strength (0.95)?**
- Ensures complete regeneration rather than simple filters
- Allows AI to place furniture contextually
- Creates cohesive room designs from scratch
- Maintains architectural constraints

### SDXL Turbo

**Model**: `stabilityai/sdxl-turbo`

**Key Parameters:**
```python
num_inference_steps = 4  # Faster inference
guidance_scale = 0.0     # Turbo mode
```

**Purpose**: Fast preview generation for quick iterations

### InstructPix2Pix

**Model**: `timbrooks/instruct-pix2pix`

**Purpose**: Targeted image editing for specific element changes

---

## Prompt Engineering

### Room Transformation Prompt Template

```python
def generate_room_prompt(style, room_type, budget, preferences):
    base_prompt = f"""
    A complete {style} style {room_type} interior design with:
    - Furniture: {get_furniture_for_room(room_type)}
    - Color palette: {get_style_colors(style)}
    - Materials: {get_style_materials(style)}
    - Lighting: {get_lighting_style(style)}
    - Budget-appropriate pieces: {budget} range
    """
    
    if preferences.get('must_haves'):
        base_prompt += f"\n- Must include: {', '.join(preferences['must_haves'])}"
    
    if preferences.get('pet_friendly'):
        base_prompt += "\n- Pet-friendly furniture and materials"
    
    if preferences.get('kid_safe'):
        base_prompt += "\n- Child-safe rounded edges and sturdy furniture"
    
    return base_prompt
```

### Style-Specific Prompts

**Minimalist:**
```
Clean lines, monochromatic palette, essential furniture only, 
open space, natural light, simple geometric forms, 
functional design, clutter-free surfaces
```

**Zen:**
```
Natural materials, bamboo elements, neutral earth tones, 
low furniture, meditation corner, plants, water features, 
minimalist accessories, soft lighting
```

**Biophilic:**
```
Indoor plants, natural wood, stone accents, large windows, 
green walls, organic shapes, nature-inspired colors, 
natural light maximization, sustainable materials
```

**Industrial:**
```
Exposed brick, metal fixtures, concrete surfaces, 
Edison bulbs, leather furniture, open pipes, 
reclaimed wood, vintage elements, muted color palette
```

**Scandinavian:**
```
Light wood tones, white walls, cozy textiles, 
hygge atmosphere, functional storage, natural materials, 
warm lighting, simple forms, minimal patterns
```

**Bohemian:**
```
Layered textiles, vibrant colors, mixed patterns, 
vintage finds, plants, macrame, eclectic furniture, 
cultural artifacts, warm lighting, cozy atmosphere
```

---

## Technical Implementation

### Image Processing Pipeline

```python
import torch
from diffusers import StableDiffusionXLPipeline
from PIL import Image

class RoomTransformer:
    def __init__(self):
        self.device = "cuda" if torch.cuda.is_available() else "cpu"
        self.pipe = StableDiffusionXLPipeline.from_pretrained(
            "stabilityai/stable-diffusion-xl-base-1.0",
            torch_dtype=torch.float16,
            use_safetensors=True
        )
        self.pipe.to(self.device)
    
    def transform_room(self, image_path, style, budget, preferences):
        # Load and preprocess image
        input_image = Image.open(image_path).convert("RGB")
        
        # Generate prompt
        prompt = self.generate_prompt(style, budget, preferences)
        
        # Run transformation
        result = self.pipe(
            prompt=prompt,
            image=input_image,
            strength=0.95,
            guidance_scale=7.5,
            num_inference_steps=50
        ).images[0]
        
        return result
    
    def generate_prompt(self, style, budget, preferences):
        # Prompt engineering logic
        pass
```

### Gradio Interface

```python
import gradio as gr

def create_interface():
    with gr.Blocks() as demo:
        gr.Markdown("# HomesToGo AI - Interior Design Platform")
        
        with gr.Tab("Upload"):
            image_input = gr.Image(type="filepath", label="Upload Room Photo")
            
        with gr.Tab("Design"):
            style_dropdown = gr.Dropdown(
                choices=["Minimalist", "Zen", "Biophilic", "Industrial", 
                        "Scandinavian", "Bohemian"],
                label="Select Style"
            )
            budget_slider = gr.Slider(
                minimum=500, maximum=50000, 
                label="Budget ($)"
            )
            
        with gr.Tab("Layout"):
            # 2D layout editor placeholder
            pass
            
        with gr.Tab("Products"):
            # Product recommendations
            pass
            
        with gr.Tab("Cart"):
            # Shopping cart
            pass
    
    return demo
```

---

## Database Schema

### User Table
```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255),
    created_at TIMESTAMP,
    preferences JSONB
);
```

### Projects Table
```sql
CREATE TABLE projects (
    project_id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(user_id),
    project_name VARCHAR(255),
    room_type VARCHAR(100),
    floor_area DECIMAL,
    budget_min DECIMAL,
    budget_max DECIMAL,
    style VARCHAR(100),
    status VARCHAR(50),
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

### Images Table
```sql
CREATE TABLE project_images (
    image_id UUID PRIMARY KEY,
    project_id UUID REFERENCES projects(project_id),
    image_type VARCHAR(50), -- 'original', 'generated', 'floor_plan'
    file_path VARCHAR(500),
    uploaded_at TIMESTAMP
);
```

### Products Table
```sql
CREATE TABLE products (
    product_id UUID PRIMARY KEY,
    vendor_id UUID REFERENCES vendors(vendor_id),
    name VARCHAR(255),
    description TEXT,
    price DECIMAL,
    sku VARCHAR(100),
    dimensions JSONB,
    style_tags TEXT[],
    image_url VARCHAR(500),
    affiliate_link VARCHAR(500)
);
```

### Cart Table
```sql
CREATE TABLE cart_items (
    cart_id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(user_id),
    product_id UUID REFERENCES products(product_id),
    quantity INTEGER,
    added_at TIMESTAMP
);
```

---

## API Endpoints

### User Management
- `POST /api/users/register` - Create new user account
- `POST /api/users/login` - Authenticate user
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile

### Project Management
- `POST /api/projects` - Create new project
- `GET /api/projects/:id` - Get project details
- `PUT /api/projects/:id` - Update project
- `DELETE /api/projects/:id` - Delete project
- `GET /api/users/:userId/projects` - List user projects

### Image Processing
- `POST /api/images/upload` - Upload room photo
- `POST /api/images/transform` - Generate AI transformation
- `GET /api/images/:projectId` - Get project images

### Product Recommendations
- `GET /api/products/recommend` - Get AI product recommendations
- `GET /api/products/:id` - Get product details
- `POST /api/products/search` - Search products by criteria

### Shopping Cart
- `POST /api/cart/add` - Add item to cart
- `GET /api/cart/:userId` - Get user cart
- `PUT /api/cart/update/:itemId` - Update cart item
- `DELETE /api/cart/remove/:itemId` - Remove from cart

### Vendor Integration
- `GET /api/vendors` - List available vendors
- `GET /api/vendors/:id/products` - Get vendor catalog
- `POST /api/vendors/sync` - Sync vendor inventory

---

## Deployment Configuration

### HP AI Studio Setup

```python
# nest_asyncio configuration (CRITICAL - must be first cell)
import nest_asyncio
nest_asyncio.apply()

# Then import other libraries
import gradio as gr
from diffusers import StableDiffusionXLPipeline
import torch
```

**Why nest_asyncio?**
- Prevents asyncio event loop conflicts in notebook environments
- Must be executed before Gradio initialization
- Critical for HP AI Studio compatibility

### Environment Variables

```bash
# .env file
HUGGINGFACE_TOKEN=hf_xxxxxxxxxxxxx
CUDA_VISIBLE_DEVICES=0
MODEL_CACHE_DIR=/path/to/models
DATABASE_URL=postgresql://user:pass@host:5432/homestogo
VENDOR_API_KEY=xxxxxxxxxxxxx
STRIPE_SECRET_KEY=sk_xxxxxxxxxxxxx
```

### Dependencies (requirements.txt)

```txt
# Core AI/ML
torch==2.0.1
diffusers==0.21.4
transformers==4.33.2
accelerate==0.23.0

# Web Interface
gradio==3.44.4

# Async handling
nest_asyncio==1.5.8

# Image Processing
Pillow==10.0.1
opencv-python==4.8.1.78

# Utilities
numpy==1.24.3
matplotlib==3.7.3

# Database
psycopg2-binary==2.9.7
sqlalchemy==2.0.21

# API
fastapi==0.103.2
uvicorn==0.23.2
requests==2.31.0
```

### Known Issues & Solutions

**Issue 1: Dependency Conflicts**
```bash
# HP AI Studio requires specific versions
pip install --break-system-packages diffusers==0.21.4
pip install --break-system-packages transformers==4.33.2
```

**Issue 2: Matplotlib Backend**
```python
# Set backend before importing pyplot
import matplotlib
matplotlib.use('Agg')  # Use non-GUI backend
```

**Issue 3: GPU Memory**
```python
# Enable memory-efficient attention
pipe.enable_attention_slicing()
pipe.enable_vae_slicing()
```

---

## Performance Optimization

### Model Loading
- Cache models locally to avoid repeated downloads
- Use `torch.float16` for GPU inference (2x faster)
- Enable xformers for memory-efficient attention

### Inference Speed
- SDXL Turbo: ~1 second per image (4 steps)
- SDXL Base: ~10 seconds per image (50 steps)
- Batch processing for multiple style options

### Scaling Considerations
- Load balancing across multiple GPU instances
- Queue system for high-traffic periods
- CDN for generated image delivery
- Database query optimization with indexes

---

## Security Measures

### Data Protection
- End-to-end encryption for uploaded photos
- Encrypted database storage for sensitive info
- HTTPS-only communication
- Regular security audits

### Authentication
- JWT-based authentication
- OAuth2 integration (Google, Apple)
- Password hashing with bcrypt
- Multi-factor authentication (planned)

### Privacy Controls
- User data export functionality
- Right to deletion (GDPR compliance)
- Granular consent management
- Anonymous usage analytics

---

## Testing Strategy

### Unit Tests
- Model inference validation
- Prompt generation accuracy
- API endpoint functionality
- Database operations

### Integration Tests
- End-to-end user flows
- Vendor API integration
- Payment processing
- Image upload and processing

### User Acceptance Testing
- Beta user feedback sessions
- A/B testing for UI elements
- Style recommendation accuracy
- Performance benchmarking

---

## Monitoring & Analytics

### System Metrics
- Model inference latency
- API response times
- Database query performance
- GPU utilization rates

### User Metrics
- Conversion rates (view → purchase)
- Style preference distribution
- Average cart value
- User session duration

### Business Metrics
- Vendor partner growth
- Revenue per user
- Commission tracking
- User retention rates

---

**Last Updated**: November 13, 2025
