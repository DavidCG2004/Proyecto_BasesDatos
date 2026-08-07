##Parte 1
import React, { createContext, useState, useEffect, useContext } from 'react';

const AuthContext = createContext();

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const storedUser = localStorage.getItem('user');
    if (storedUser) {
      setUser(JSON.parse(storedUser));
    }
    setLoading(false);
  }, []);

  const login = (userData) => {
    setUser(userData);
    localStorage.setItem('user', JSON.stringify(userData));
  };

  const logout = () => {
    setUser(null);
    localStorage.removeItem('user');
  };

  return (
    <AuthContext.Provider value={{ user, login, logout, loading }}>
      {!loading && children}
    </AuthContext.Provider>
  );
};

export const useAuth = () => useContext(AuthContext);


#Parte 2 

import React from 'react';
import { Outlet, useNavigate, useLocation } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';
import { LogOut, ArrowLeft } from 'lucide-react';

const DashboardLayout = () => {
  const { logout } = useAuth();
  const navigate = useNavigate();
  const location = useLocation();

  const handleLogout = () => {
    logout();
    navigate('/login');
  };

  const isHome = location.pathname === '/dashboard';

  return (
    <div className="min-h-screen bg-[black]">
      <header className="bg-[#374151] px-6 py-4 flex justify-between items-center border-b border-[white]">
        
        <div>
          {!isHome ? (
            <button 
              onClick={() => navigate('/dashboard')}
              className="flex items-center gap-2 text-[white] hover:text-[#f9fafb] transition-colors">
              <ArrowLeft size={20} />
              Volver al Home
            </button>
          ) : (
            <h1 className="text-xl font-bold text-[white]">TuTi Admin</h1>
          )}
        </div>
        

        <button 
          onClick={handleLogout}
          className="flex items-center gap-2 px-4 py-2 bg-red-600 hover:bg-red-700 text-white rounded transition-colors">
          <LogOut size={18} />
          Cerrar Sesion
        </button>
      </header>

      {/* Contenido Principal */}
      <main className="p-6 max-w-7xl mx-auto">
        <Outlet />
      </main>
    </div>
  );
};

export default DashboardLayout;


#Parte 3
import React, { useState, useEffect } from 'react';
import api from '../api';

const Clientes = () => {
  const [clientes, setClientes] = useState([]);
  const [loading, setLoading] = useState(true);

  // Estados para CRUD
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [editingId, setEditingId] = useState(null);
  const [formData, setFormData] = useState({
    firstName: '',
    lastName: '',
    email: '',
    phone: '',
    city: ''
  });

  useEffect(() => {
    const fetchClientes = async () => {
      try {
        const response = await api.get('/users');
        setClientes(response.data.users);
      } catch (error) {
        console.error('Error fetching users:', error);
      } finally {
        setLoading(false);
      }
    };
    fetchClientes();
  }, []);

  const handleInputChange = (e) => {
    const { name, value } = e.target;
    setFormData({ ...formData, [name]: value });
  };

  const openModal = (cliente = null) => {
    if (cliente) {
      setEditingId(cliente.id);
      setFormData({
        firstName: cliente.firstName,
        lastName: cliente.lastName,
        email: cliente.email,
        phone: cliente.phone,
        city: cliente.address?.city || ''
      });
    } else {
      setEditingId(null);
      setFormData({ firstName: '', lastName: '', email: '', phone: '', city: '' });
    }
    setIsModalOpen(true);
  };

  const closeModal = () => {
    setIsModalOpen(false);
    setEditingId(null);
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (editingId) {
      setClientes(clientes.map(c => 
        c.id === editingId 
          ? { ...c, firstName: formData.firstName, lastName: formData.lastName, email: formData.email, phone: formData.phone, address: { ...c.address, city: formData.city } }
          : c
      ));
    } else {
      const newCliente = {
        id: Date.now(),
        image: null,
        firstName: formData.firstName,
        lastName: formData.lastName,
        email: formData.email,
        phone: formData.phone,
        address: { city: formData.city }
      };
      setClientes([newCliente, ...clientes]);
    }
    closeModal();
  };


  const handleDelete = (id) => {
    if(window.confirm('¿Eliminar cliente?')) {
      setClientes(clientes.filter(c => c.id !== id));
    }
  };

  return (
    <div>
      <div className="flex justify-between items-center mb-6">
        <h1 className="text-2xl font-bold">Clientes</h1>

        
        <button
          className="px-4 py-2 bg-gray-600 hover:bg-gray-500 text-white rounded"
          onClick={() => openModal()}
        >
          + Nuevo Cliente
        </button>
      </div>



      <div className="bg-[#374151] border border-[transparent] rounded p-4">
        {loading ? (
          <div className="py-8 text-center text-[white]">Cargando...</div>
        ) : (
          <div className="overflow-x-auto">
            <table className="w-full text-left border-collapse">
              <thead>
                <tr className="border-b border-[#4b5563]">
                  <th className="p-3 text-sm text-[white] font-semibold">Imagen</th>
                  <th className="p-3 text-sm text-[white] font-semibold">Nombre</th>
                  <th className="p-3 text-sm text-[white] font-semibold">Email</th>
                  <th className="p-3 text-sm text-[white] font-semibold">Teléfono</th>
                  <th className="p-3 text-sm text-[white] font-semibold">Ciudad</th>
                  <th className="p-3 text-sm text-[white] font-semibold">Acciones</th>
                </tr>
              </thead>
              <tbody>
                {clientes.map(cliente => (
                  <tr key={cliente.id} className="border-b border-[transparent] hover:bg-[#4b5563]">
                    <td className="p-3">
                      <img src={cliente.image} alt={cliente.firstName} className="w-10 h-10 rounded-full bg-white" />
                    </td>
                    <td className="p-3 font-bold">{cliente.firstName} {cliente.lastName}</td>
                    <td className="p-3 text-[white]">{cliente.email}</td>
                    <td className="p-3 text-[white]">{cliente.phone}</td>
                    <td className="p-3 text-[white]">{cliente.address?.city}</td>
                    <td className="p-3">



                      <button className="px-3 py-1 bg-gray-600 hover:bg-gray-500 rounded text-sm mr-2" onClick={() => openModal(cliente)}>Editar</button>
                      <button className="px-3 py-1 bg-red-600 hover:bg-red-700 rounded text-sm text-white" onClick={() => handleDelete(cliente.id)}>Eliminar</button>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        )}
      </div>

      {/* Modal */}
      {isModalOpen && (

        <div className="fixed inset-0 bg-black/80 flex items-center justify-center z-50">
          <div className="bg-[#374151] border border-[transparent] w-full max-w-lg p-6 rounded shadow-lg">
            <h2 className="text-xl font-bold mb-4">{editingId ? 'Editar Cliente' : 'Nuevo Cliente'}</h2>
            <form onSubmit={handleSubmit}>
              <div className="flex gap-4">


                <div className="mb-4 flex-1">
                  <label className="block mb-1 text-sm text-[white]">Nombre</label>
                  <input type="text" name="firstName" className="w-full bg-[#374151] border border-[#4b5563] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500" value={formData.firstName} onChange={handleInputChange} required />
                </div>
                <div className="mb-4 flex-1">
                  <label className="block mb-1 text-sm text-[white]">Apellido</label>
                  <input type="text" name="lastName" className="w-full bg-[#374151] border border-[#4b5563] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500" value={formData.lastName} onChange={handleInputChange} required />
                </div>
              </div>
              <div className="mb-4">
                <label className="block mb-1 text-sm text-[white]">Email</label>
                <input type="email" name="email" className="w-full bg-[#374151] border border-[#4b5563] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500" value={formData.email} onChange={handleInputChange} required />
              </div>
              <div className="flex gap-4">
                <div className="mb-4 flex-1">
                  <label className="block mb-1 text-sm text-[white]">Teléfono</label>
                  <input type="text" name="phone" className="w-full bg-[#374151] border border-[#4b5563] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500" value={formData.phone} onChange={handleInputChange} />
                </div>
                <div className="mb-4 flex-1">
                  <label className="block mb-1 text-sm text-[white]">Ciudad</label>
                  <input type="text" name="city" className="w-full bg-[#374151] border border-[#4b5563] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500" value={formData.city} onChange={handleInputChange} />
                </div>
              </div>
              
              <div className="flex gap-2 mt-4">
                <button type="button" className="flex-1 py-2 bg-gray-600 hover:bg-gray-500 rounded text-white" onClick={closeModal}>Cancelar</button>
                <button type="submit" className="flex-1 py-2 bg-blue-600 hover:bg-blue-700 rounded text-white">{editingId ? 'Guardar' : 'Añadir'}</button>
              </div>
            </form>
          </div>
        </div>
      )}
    </div>
  );
};

export default Clientes;


#Parte 4

import React from 'react';
import { useAuth } from '../context/AuthContext';
import { Package, Users, ShoppingCart } from 'lucide-react';
import { Link } from 'react-router-dom';

const Dashboard = () => {
  const { user } = useAuth();

  return (
    <div>
      <header className="mb-8">
        <h1 className="text-2xl font-bold mb-2">Hola, {user?.firstName}</h1>
        <p className="text-[white]">Selecciona el modulo que deseas administrar</p>
      </header>

      <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
        
        {/* Card Productos */}
        <Link to="/dashboard/productos" className="block p-6 bg-[#374151] rounded border border-[transparent] hover:bg-[gray] transition-colors">
          <Package size={32} className="text-[white] mb-4" />
          <h3 className="text-lg font-bold mb-2">Productos</h3>
          <p className="text-[white] text-sm">Gestionar catalogo</p>
        </Link>

        {/* Card Clientes */}
        <Link to="/dashboard/clientes" className="block p-6 bg-[#374151] rounded border border-[transparent] hover:bg-[gray] transition-colors">
          <Users size={32} className="text-[white] mb-4" />
          <h3 className="text-lg font-bold mb-2">Clientes</h3>
          <p className="text-[white] text-sm">Gestionar usuarios</p>
        </Link>

        {/* Card Pedidos */}
        <Link to="/dashboard/pedidos" className="block p-6 bg-[#374151] rounded border border-[transparent] hover:bg-[gray] transition-colors">
          <ShoppingCart size={32} className="text-[white] mb-4" />
          <h3 className="text-lg font-bold mb-2">Pedidos</h3>
          <p className="text-[white] text-sm">Gestionar carritos</p>
        </Link>

      </div>
    </div>
  );
};

export default Dashboard;


#Parte 5 
import React, { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';
import api from '../api';

const Login = () => {
  const [username, setUsername] = useState('emilys');
  const [password, setPassword] = useState('emilyspass');
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);
  const { login } = useAuth();
  const navigate = useNavigate();

  const handleSubmit = async (e) => {
    e.preventDefault();
    setError('');
    setLoading(true);

    try {
      const response = await api.post('/auth/login', { username, password });
      login(response.data);
      navigate('/dashboard');
    } catch (err) {
      setError(err.response?.data?.message || 'Error al iniciar sesión');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="flex items-center justify-center min-h-screen bg-[black]">
      <div className="bg-[#1f2937] p-8 w-full max-w-md border border-[#4b5563] rounded shadow-lg">
        <h2 className="text-xl font-bold mb-6 text-center text-white">Login TuTi</h2>

        {error && (
          <div className="bg-red-900 text-red-200 text-center px-4 py-2 rounded mb-4 text-sm">
            {error}
          </div>
        )}

        <form onSubmit={handleSubmit}>
          <div className="mb-4">
            <label className="block mb-1 text-sm text-[white]">Usuario</label>
            <input
              type="text"
              className="w-full bg-[#1f2937] border border-[#4b5563] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500"
              value={username}
              onChange={(e) => setUsername(e.target.value)}
              required
            />
          </div>

          <div className="mb-6">
            <label className="block mb-1 text-sm text-[white]">Contraseña</label>
            <input
              type="password"
              className="w-full bg-[#1f2937] border border-[#4b5563] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500"
              value={password}
              onChange={(e) => setPassword(e.target.value)}
              required
            />
          </div>

          <button
            type="submit"
            className="w-full py-2 bg-blue-600 hover:bg-blue-700 text-white rounded font-bold disabled:opacity-50"
            disabled={loading}
          >
            {loading ? 'Iniciando...' : 'Entrar'}
          </button>
        </form>
      </div>
    </div>
  );
};

export default Login;

#Parte 6 

import React, { useState, useEffect } from 'react';
import api from '../api';

const Pedidos = () => {
  const [pedidos, setPedidos] = useState([]);
  const [availableProducts, setAvailableProducts] = useState([]);
  const [loading, setLoading] = useState(true);

  // Estados para CRUD
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [editingId, setEditingId] = useState(null);
  const [formData, setFormData] = useState({
    userId: '',
    productId: '',
    quantity: 1
  });

  useEffect(() => {
    const fetchData = async () => {
      try {
        const [cartsRes, productsRes] = await Promise.all([
          api.get('/carts'),
          api.get('/products?limit=100') // Obtener suficientes productos para el selector
        ]);
        setPedidos(cartsRes.data.carts);
        setAvailableProducts(productsRes.data.products);
      } catch (error) {
        console.error('Error fetching data:', error);
      } finally {
        setLoading(false);
      }
    };
    fetchData();
  }, []);

  const handleInputChange = (e) => {
    const { name, value } = e.target;
    setFormData({ ...formData, [name]: value });
  };

  const openModal = (pedido = null) => {
    if (pedido) {
      setEditingId(pedido.id);
      const mainProduct = pedido.products?.[0];
      setFormData({
        userId: pedido.userId,
        productId: mainProduct?.id || '',
        quantity: mainProduct?.quantity || 1
      });
    } else {
      setEditingId(null);
      setFormData({ userId: '', productId: '', quantity: 1 });
    }
    setIsModalOpen(true);
  };

  const closeModal = () => {
    setIsModalOpen(false);
    setEditingId(null);
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    
    const product = availableProducts.find(p => p.id === Number(formData.productId));
    if (!product) return alert('Por favor, selecciona un producto válido.');

    const qty = Number(formData.quantity);
    const total = product.price * qty;
    const discountedTotal = Number((total * 0.9).toFixed(2));

    const cartData = {
      userId: Number(formData.userId),
      totalProducts: 1,
      totalQuantity: qty,
      total: total,
      discountedTotal: discountedTotal,
      products: [
        {
          id: product.id,
          title: product.title,
          price: product.price,
          quantity: qty,
          total: total,
          discountPercentage: 10,
          discountedTotal: discountedTotal,
          thumbnail: product.thumbnail
        }
      ]
    };

    if (editingId) {
      setPedidos(pedidos.map(p => p.id === editingId ? { ...p, ...cartData } : p));
    } else {
      const newPedido = { id: Date.now(), ...cartData };
      setPedidos([newPedido, ...pedidos]);
    }
    closeModal();
  };

  const handleDelete = (id) => {
    if(window.confirm('¿Eliminar pedido?')) {
      setPedidos(pedidos.filter(p => p.id !== id));
    }
  };

  return (
    <div>
      <div className="flex justify-between items-center mb-6">
        <h1 className="text-2xl font-bold">Pedidos</h1>
        <button
          className="px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white rounded"
          onClick={() => openModal()}>
          + Nuevo Pedido
        </button>
      </div>

      <div className="bg-[#374151] border border-[#4b5563] rounded p-4">
        {loading ? (
          <div className="py-8 text-center text-[#9ca3af]">Cargando...</div>
        ) : (
          <div className="overflow-x-auto">
            <table className="w-full text-left border-collapse">
              <thead>
                <tr className="border-b border-[#4b5563]">
                  <th className="p-3 text-sm text-[#9ca3af] font-semibold">ID</th>
                  <th className="p-3 text-sm text-[#9ca3af] font-semibold">Usuario</th>
                  <th className="p-3 text-sm text-[#9ca3af] font-semibold">Productos</th>
                  <th className="p-3 text-sm text-[#9ca3af] font-semibold">Cant</th>
                  <th className="p-3 text-sm text-[#9ca3af] font-semibold">Original</th>
                  <th className="p-3 text-sm text-[#9ca3af] font-semibold">Con Descuento</th>
                  <th className="p-3 text-sm text-[#9ca3af] font-semibold">Acciones</th>
                </tr>
              </thead>
              <tbody>
                {pedidos.map(pedido => (
                  <tr key={pedido.id} className="border-b border-[transparent] hover:bg-[#4b5563]">
                    <td className="p-3 font-bold">#{pedido.id}</td>
                    <td className="p-3 text-[white]">{pedido.userId}</td>
                    <td className="p-3 text-[white] max-w-[200px] truncate" title={pedido.products?.map(p => p.title).join(', ')}>
                      {pedido.products?.map(p => p.title).join(', ') || 'N/A'}
                    </td>
                    <td className="p-3 text-[white]">{pedido.totalQuantity}</td>
                    <td className="p-3 text-[white]">${pedido.total}</td>
                    <td className="p-3 text-[white] font-bold">${pedido.discountedTotal}</td>
                    <td className="p-3">
                      <button className="px-3 py-1 bg-gray-600 hover:bg-gray-500 rounded text-sm mr-2" onClick={() => openModal(pedido)}>Editar</button>
                      <button className="px-3 py-1 bg-red-600 hover:bg-red-700 rounded text-sm text-white" onClick={() => handleDelete(pedido.id)}>Eliminar</button>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        )}
      </div>

      {/* Modal */}
      {isModalOpen && (
        <div className="fixed inset-0 bg-black/80 flex items-center justify-center z-50">
          <div className="bg-[#1f2937] border border-[#4b5563] w-full max-w-lg p-6 rounded shadow-lg">
            <h2 className="text-xl font-bold mb-4">{editingId ? 'Editar Pedido' : 'Nuevo Pedido'}</h2>
            <form onSubmit={handleSubmit}>
              <div className="mb-4">


                <label className="block mb-1 text-sm text-[white]">ID del Usuario</label>
                <input type="number" name="userId" className="w-full bg-[#374151] border border-[transparent] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500" value={formData.userId} onChange={handleInputChange} required />
              </div>
              
              <div className="mb-4">
                <label className="block mb-1 text-sm text-[white]">Producto</label>
                <select 
                  name="productId" 
                  className="w-full bg-[#374151] border border-[transparent] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500"
                  value={formData.productId} 
                  onChange={handleInputChange} 
                  required
                >
                  <option value="" disabled>Selecciona un producto...</option>
                  {availableProducts.map(product => (
                    <option key={product.id} value={product.id}>
                      {product.title} (${product.price})
                    </option>
                  ))}
                </select>
              </div>

              <div className="mb-4">
                <label className="block mb-1 text-sm text-[white]">Cantidad</label>
                <input type="number" min="1" name="quantity" className="w-full bg-[#374151] border border-[transparent] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500" value={formData.quantity} onChange={handleInputChange} required />
              </div>
              
              <div className="flex gap-2">
                <button type="button" className="flex-1 py-2 bg-gray-600 hover:bg-gray-500 rounded text-white" onClick={closeModal}>Cancelar</button>
                <button type="submit" className="flex-1 py-2 bg-blue-600 hover:bg-blue-700 rounded text-white">{editingId ? 'Guardar' : 'Crear'}</button>
              </div>
            </form>
          </div>
        </div>
      )}
    </div>
  );
};

export default Pedidos;


#Parte 7 
import React, { useState, useEffect } from 'react';
import api from '../api';

const Productos = () => {
  const [productos, setProductos] = useState([]);
  const [loading, setLoading] = useState(true);
  
  // Estados para CRUD
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [editingId, setEditingId] = useState(null);
  const [formData, setFormData] = useState({
    title: '',
    price: '',
    stock: '',
    description: ''
  });

  useEffect(() => {
    const fetchProductos = async () => {
      try {
        const response = await api.get('/products');
        setProductos(response.data.products);
      } catch (error) {
        console.error('Error fetching products:', error);
      } finally {
        setLoading(false);
      }
    };
    fetchProductos();
  }, []);

  const handleInputChange = (e) => {
    const { name, value } = e.target;
    setFormData({ ...formData, [name]: value });
  };

  const openModal = (producto = null) => {
    if (producto) {
      setEditingId(producto.id);
      setFormData({
        title: producto.title,
        price: producto.price,
        stock: producto.stock,
        description: producto.description
      });
    } else {
      setEditingId(null);
      setFormData({ title: '', price: '', stock: '', description: '' });
    }
    setIsModalOpen(true);
  };

  const closeModal = () => {
    setIsModalOpen(false);
    setEditingId(null);
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (editingId) {
      setProductos(productos.map(p => 
        p.id === editingId 
          ? { ...p, ...formData, price: Number(formData.price), stock: Number(formData.stock) } 
          : p
      ));
    } else {
      const newProduct = {
        id: Date.now(),
        thumbnail: null,
        rating: 5.0,
        ...formData,
        price: Number(formData.price),
        stock: Number(formData.stock)
      };
      setProductos([newProduct, ...productos]);
    }
    closeModal();
  };

  const handleDelete = (id) => {
    if(window.confirm('¿Eliminar producto?')) {
      setProductos(productos.filter(p => p.id !== id));
    }
  };

  return (
    <div>
      <div className="flex justify-between items-center mb-6">
        <h1 className="text-2xl font-bold">Productos</h1>
        <button
          className="px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white rounded"
          onClick={() => openModal()}
        >
          + Nuevo Producto
        </button>
      </div>

      {loading ? (
        <div className="py-8 text-center text-[#9ca3af]">Cargando...</div>
      ) : (
        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          {productos.map(producto => (
            <div key={producto.id} className="bg-[#374151] border border-[transparent] rounded flex flex-col">
              <div className="h-40 bg-white flex items-center justify-center p-2 rounded-t">
                <img src={producto.thumbnail} alt={producto.title} className="max-w-full max-h-full object-contain" />
              </div>
              <div className="p-4 flex-1 flex flex-col">
                <div className="flex justify-between items-start mb-2">
                  <h3 className="font-bold text-sm truncate pr-2">{producto.title}</h3>
                  <span className="text-white font-bold text-sm">${producto.price}</span>
                </div>
                <p className="text-[white] text-xs flex-1 mb-4">
                  {producto.description.substring(0, 60)}...
                </p>
                <div className="flex justify-between text-xs text-[white] mb-4">
                  <span>Stock: {producto.stock}</span>
                  <span>R: {producto.rating}</span>
                </div>
                <div className="flex gap-2">
                  <button
                    className="flex-1 py-1 bg-gray-600 hover:bg-gray-500 rounded text-sm"
                    onClick={() => openModal(producto)}
                  >
                    Editar
                  </button>
                  <button
                    className="flex-1 py-1 bg-red-600 hover:bg-red-700 rounded text-sm text-white"
                    onClick={() => handleDelete(producto.id)}
                  >
                    Eliminar
                  </button>
                </div>
              </div>
            </div>
          ))}
        </div>
      )}

      {/* Modal Form */}
      {isModalOpen && (
        <div className="fixed inset-0 bg-black/80 flex items-center justify-center z-50">
          <div className="bg-[#1f2937] border border-[transparent] w-full max-w-lg p-6 rounded shadow-lg">
            <h2 className="text-xl font-bold mb-4">{editingId ? 'Editar Producto' : 'Añadir Producto'}</h2>
            <form onSubmit={handleSubmit}>


              <div className="mb-4">
                <label className="block mb-1 text-sm text-[white]">Titulo</label>
                <input type="text" name="title" className="w-full bg-[#374151] border border-[transparent] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500" value={formData.title} onChange={handleInputChange} required />
              </div>
              <div className="flex gap-4">
                <div className="mb-4 flex-1">
                  <label className="block mb-1 text-sm text-[white]">Precio ($)</label>
                  <input type="number" step="0.01" name="price" className="w-full bg-[#374151] border border-[transparent] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500" value={formData.price} onChange={handleInputChange} required />
                </div>
                <div className="mb-4 flex-1">
                  <label className="block mb-1 text-sm text-[white]">Stock</label>
                  <input type="number" name="stock" className="w-full bg-[#374151] border border-[transparent] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500" value={formData.stock} onChange={handleInputChange} required />
                </div>
              </div>
              <div className="mb-4">
                <label className="block mb-1 text-sm text-[white]">Descripcion</label>
                <textarea name="description" rows="3" className="w-full bg-[#374151] border border-[transparent] text-white px-3 py-2 rounded focus:outline-none focus:border-blue-500 resize-none" value={formData.description} onChange={handleInputChange} required></textarea>
              </div>
              <div className="flex gap-2 mt-4">
                <button type="button" className="flex-1 py-2 bg-gray-600 hover:bg-gray-500 rounded text-white" onClick={closeModal}>Cancelar</button>
                <button type="submit" className="flex-1 py-2 bg-blue-600 hover:bg-blue-700 rounded text-white">{editingId ? 'Guardar' : 'Añadir'}</button>
              </div>
            </form>
          </div>
        </div>
      )}
    </div>
  );
};

export default Productos;


#Parte 8 

import axios from 'axios';

const api = axios.create({
  baseURL: 'https://dummyjson.com',
});


export default api;


#Parte 9 
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { AuthProvider, useAuth } from './context/AuthContext';
import Login from './pages/Login';
import DashboardLayout from './layouts/DashboardLayout';
import Dashboard from './pages/Dashboard';
import Productos from './pages/Productos';
import Clientes from './pages/Clientes';
import Pedidos from './pages/Pedidos';
import './index.css';

const ProtectedRoute = ({ children }) => {
  const { user } = useAuth();
  if (!user) {
    return <Navigate to="/login" replace />;
  }
  return children;
};

function AppRoutes() {
  const { user } = useAuth();
  
  return (
    <Routes>
      <Route path="/" element={<Navigate to={user ? "/dashboard" : "/login"} replace />} />
      <Route path="/login" element={!user ? <Login /> : <Navigate to="/dashboard" replace />} />
      
      <Route 
        path="/dashboard" 
        element={
          <ProtectedRoute>
            <DashboardLayout />
          </ProtectedRoute>
        }>
          
        <Route index element={<Dashboard />} />
        <Route path="productos" element={<Productos />} />
        <Route path="clientes" element={<Clientes />} />
        <Route path="pedidos" element={<Pedidos />} />
      </Route>
      
      <Route path="*" element={<Navigate to="/" replace />} />
    </Routes>
  );
}

function App() {
  return (
    <AuthProvider>
      <Router>
        <AppRoutes />
      </Router>
    </AuthProvider>
  );
}

export default App;

