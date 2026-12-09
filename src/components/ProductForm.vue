<template>
  <div class="action-button">
    <button @click="saveProduct" class="button">Save Product</button>
  </div>

  <br />

  <div v-if="showValidationErrors" class="error">
    <br />
    <ul v-for="error in validationErrors" :key="error">
      <li>{{ error }}</li>
    </ul>
  </div>

  <!-- Keep manual product management without AI generation -->
  <div class="product-form">
    <table>
      <tr>
        <td><label for="product-name">Name</label></td>
        <td>
          <input id="product-name" placeholder="Product Name" v-model="product.name" />
        </td>
      </tr>

      <tr>
        <!-- Indicate that product prices are entered in CAD -->
        <td><label for="product-price">Price (CAD)</label></td>
        <td>
          <input id="product-price" placeholder="Product Price" v-model="product.price" type="number" step="0.01" />
        </td>
      </tr>

      <tr>
        <td><label for="product-description">Description</label></td>
        <td>
          <textarea rows="8" id="product-description" placeholder="Product Description" v-model="product.description" />
          <input type="hidden" v-model="product.id" />
        </td>
      </tr>

      <tr>
        <td><label for="product-image">Image</label></td>
        <td>
          <!-- Allow employees to enter an image path manually -->
          <input id="product-image" placeholder="Product Image Path" v-model="product.image" />

          <img v-if="product.image" :src="product.image" alt="Product Image" />
        </td>
      </tr>
    </table>
  </div>
</template>

<script>
const productServiceUrl = '/product/';

async function readResponse(response) {
  const text = await response.text();
  let data;

  try {
    data = JSON.parse(text);
  } catch {
    data = {};
  }

  if (!response.ok) {
    const message = data.detail || data.error;
    throw new Error(
      typeof message === 'string'
        ? message
        : 'Request failed (HTTP ' + response.status + ')'
    );
  }

  return data;
}

export default {
  name: 'ProductForm',
  props: ['products'],
  emits: ['addProductsToList', 'updateProductInList'],

  data() {
    return {
      product: {
        id: 0,
        name: '',
        image: '/placeholder.png',
        description: '',
        price: 0.00
      },
      showValidationErrors: false
    };
  },

  mounted() {
    // Load existing product details when editing a product
    if (this.$route.params.id) {
      const product = this.products.find(
        product => product.id == this.$route.params.id
      );

      if (product) {
        this.product = Object.assign({}, product);
      }
    }
  },

  computed: {
    validationErrors() {
      let errors = [];

      if (this.product.name.trim().length === 0) {
        errors.push('Please enter a product name');
      }

      if (this.product.description.trim().length === 0) {
        errors.push('Please enter a product description');
      }

      // Validate the price before sending it to Product Service
      const price = Number(this.product.price);

      if (!Number.isFinite(price) || price <= 0) {
        errors.push('Please enter a price greater than 0');
      }

      return errors;
    }
  },

  methods: {
    saveProduct() {
      if (this.validationErrors.length > 0) {
        this.showValidationErrors = true;
        return;
      }

      // Use POST for new products and PUT for existing products
      let method = 'PUT';

      if (this.$route.path.includes('add')) {
        method = 'POST';
      }

      this.product.price = Number(this.product.price);

      fetch(`${productServiceUrl}`, {
        method: method,
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(this.product)
      })
        .then(readResponse)
        .then(product => {
          alert('Product saved successfully');

          if (method === 'PUT') {
            this.$emit('updateProductInList', this.product);
          } else {
            this.$emit('addProductsToList', product);
          }

          this.$router.push(`/product/${product.id}`);
        })
        .catch(error => {
          console.log(error);
          alert(error.message);
        });
    }
  }
};
</script>

<style scoped>
ul {
  justify-content: center;
  list-style: none;
  margin: 0;
  padding: 0;
  width: 100%;
  color: #ff0000;
}

/* Display a preview of the manually selected product image */
img {
  width: 100%;
  max-width: 240px;
  height: auto;
}

table {
  border-collapse: collapse;
}

td {
  vertical-align: middle;
  border: none;
}

.product-form {
  display: flex;
  justify-content: center;
}

.product-form input {
  padding: 5px;
  margin: 5px;
}
</style>