#Proyecto base de datos

## Parte 1 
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

##Parte 2
import React from 'react';
import { Outlet, Link, useNavigate, useLocation } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';
import { LayoutDashboard, Users, ShoppingCart, Package, LogOut } from 'lucide-react';

const DashboardLayout = () => {
  const { user, logout } = useAuth();
  const navigate = useNavigate();
  const location = useLocation();

  const handleLogout = () => {
    logout();
    navigate('/login');
  };

  const navItems = [
    { path: '/dashboard', label: 'Inicio', icon: <LayoutDashboard size={20} /> },
    { path: '/dashboard/productos', label: 'Productos', icon: <Package size={20} /> },
    { path: '/dashboard/clientes', label: 'Clientes (Users)', icon: <Users size={20} /> },
    { path: '/dashboard/pedidos', label: 'Pedidos (Carts)', icon: <ShoppingCart size={20} /> },
  ];

  return (
    <div className="flex min-h-screen bg-[#111111]">
      {/* Sidebar */}
      <aside className="glass w-64 m-3 flex flex-col rounded-xl">
        <div className="p-6 border-b border-white/[0.06]">
          <h2 className="text-lg font-semibold flex items-center gap-3">
            <div className="w-2.5 h-2.5 rounded-full bg-[#e5e5e5] shadow-[0_0_8px_rgba(229,229,229,0.5)]"></div>
            TuTi Store Admin
          </h2>
        </div>
        
        <div className="p-4 flex flex-col gap-1 flex-1">
          {navItems.map((item) => {
            const isActive = location.pathname === item.path;
            return (
              <Link
                key={item.path}
                to={item.path}
                className={`flex items-center gap-3 px-3 py-3 rounded-lg text-sm transition-colors border-l-[3px] ${
                  isActive
                    ? 'text-white bg-white/[0.06] font-medium border-[#e5e5e5]'
                    : 'text-[#888888] border-transparent hover:text-[#fafafa] hover:bg-white/[0.03]'
                }`}
              >
                {React.cloneElement(item.icon, { 
                  className: isActive ? 'text-[#e5e5e5]' : 'text-current' 
                })}
                {item.label}
              </Link>
            );
          })}
        </div>

        <div className="p-4 border-t border-white/[0.06]">
          <div className="mb-3 flex items-center gap-3">
            <div className="w-9 h-9 rounded-full bg-[#222222] flex items-center justify-center overflow-hidden">
              <img src={user?.image} alt={user?.username} className="w-full h-full rounded-full object-cover" />
            </div>
            <div className="overflow-hidden">
              <div className="text-sm font-medium truncate">{user?.firstName} {user?.lastName}</div>
              <div className="text-xs text-[#666666]">{user?.email}</div>
            </div>
          </div>
          <button 
            onClick={handleLogout}
            className="flex items-center gap-2 w-full px-3 py-2.5 rounded-lg bg-[rgba(248,113,113,0.08)] text-[#f87171] hover:bg-[rgba(248,113,113,0.15)] transition-colors cursor-pointer text-sm font-medium border-none"
          >
            <LogOut size={18} />
            Cerrar Sesión
          </button>
        </div>
      </aside>

      {/* Main Content */}
      <main className="flex-1 p-6 pl-3 overflow-y-auto">
        <Outlet />
      </main>
    </div>
  );
};

export default DashboardLayout;


##Parte 3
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
    <div className="animate-fade-in">
      <div className="flex justify-between items-center mb-8">
        <div>
          <h1 className="text-2xl font-semibold mb-1">Clientes</h1>
          <p className="text-[#888888] text-sm">Listado de usuarios (Mock CRUD)</p>
        </div>
        <button
          className="px-5 py-2.5 rounded-lg font-medium text-[#111111] bg-[#e5e5e5] hover:bg-white transition-colors cursor-pointer text-sm"
          onClick={() => openModal()}
        >
          + Nuevo Cliente
        </button>
      </div>

      <div className="glass p-1">
        {loading ? (
          <div className="py-12 text-center text-[#888888]">Cargando clientes...</div>
        ) : (
          <div className="overflow-x-auto rounded-xl">
            <table className="w-full text-left">
              <thead>
                <tr>
                  <th className="uppercase text-xs font-semibold text-[#666666] tracking-wider p-4 border-b border-white/[0.06] bg-white/[0.02]">Avatar</th>
                  <th className="uppercase text-xs font-semibold text-[#666666] tracking-wider p-4 border-b border-white/[0.06] bg-white/[0.02]">Nombre</th>
                  <th className="uppercase text-xs font-semibold text-[#666666] tracking-wider p-4 border-b border-white/[0.06] bg-white/[0.02]">Email</th>
                  <th className="uppercase text-xs font-semibold text-[#666666] tracking-wider p-4 border-b border-white/[0.06] bg-white/[0.02]">Teléfono</th>
                  <th className="uppercase text-xs font-semibold text-[#666666] tracking-wider p-4 border-b border-white/[0.06] bg-white/[0.02]">Ciudad</th>
                  <th className="uppercase text-xs font-semibold text-[#666666] tracking-wider p-4 border-b border-white/[0.06] bg-white/[0.02]">Acciones</th>
                </tr>
              </thead>
              <tbody>
                {clientes.map(cliente => (
                  <tr key={cliente.id} className="hover:bg-white/[0.02] transition-colors">
                    <td className="p-4 border-b border-white/[0.04] text-sm">
                      <img src={cliente.image} alt={cliente.firstName} className="w-10 h-10 rounded-full bg-white/10" />
                    </td>
                    <td className="p-4 border-b border-white/[0.04] text-sm font-medium">{cliente.firstName} {cliente.lastName}</td>
                    <td className="p-4 border-b border-white/[0.04] text-sm text-[#888888]">{cliente.email}</td>
                    <td className="p-4 border-b border-white/[0.04] text-sm text-[#888888]">{cliente.phone}</td>
                    <td className="p-4 border-b border-white/[0.04] text-sm text-[#888888]">{cliente.address?.city}</td>
                    <td className="p-4 border-b border-white/[0.04] text-sm">
                      <button className="text-xs px-3 py-1.5 rounded-lg bg-white/[0.06] text-[#e5e5e5] hover:bg-white/[0.12] transition-colors cursor-pointer mr-2" onClick={() => openModal(cliente)}>Editar</button>
                      <button className="text-xs px-3 py-1.5 rounded-lg bg-[rgba(248,113,113,0.1)] text-[#f87171] hover:bg-[rgba(248,113,113,0.2)] transition-colors cursor-pointer" onClick={() => handleDelete(cliente.id)}>Eliminar</button>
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
        <div className="fixed inset-0 bg-black/60 backdrop-blur-sm flex items-center justify-center z-50">
          <div className="glass w-full max-w-lg p-8 animate-fade-in">
            <h2 className="text-xl font-semibold mb-6">{editingId ? 'Editar Cliente' : 'Nuevo Cliente'}</h2>
            <form onSubmit={handleSubmit}>
              <div className="flex gap-4">
                <div className="mb-4 flex-1">
                  <label className="block mb-2 text-sm text-[#888888] font-medium">Nombre</label>
                  <input type="text" name="firstName" className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] px-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors" value={formData.firstName} onChange={handleInputChange} required />
                </div>
                <div className="mb-4 flex-1">
                  <label className="block mb-2 text-sm text-[#888888] font-medium">Apellido</label>
                  <input type="text" name="lastName" className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] px-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors" value={formData.lastName} onChange={handleInputChange} required />
                </div>
              </div>
              <div className="mb-4">
                <label className="block mb-2 text-sm text-[#888888] font-medium">Email</label>
                <input type="email" name="email" className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] px-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors" value={formData.email} onChange={handleInputChange} required />
              </div>
              <div className="flex gap-4">
                <div className="mb-4 flex-1">
                  <label className="block mb-2 text-sm text-[#888888] font-medium">Teléfono</label>
                  <input type="text" name="phone" className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] px-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors" value={formData.phone} onChange={handleInputChange} />
                </div>
                <div className="mb-4 flex-1">
                  <label className="block mb-2 text-sm text-[#888888] font-medium">Ciudad</label>
                  <input type="text" name="city" className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] px-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors" value={formData.city} onChange={handleInputChange} />
                </div>
              </div>
              <div className="flex gap-3 mt-6">
                <button type="button" className="flex-1 py-3 rounded-lg bg-white/[0.06] text-[#e5e5e5] hover:bg-white/[0.12] transition-colors cursor-pointer font-medium" onClick={closeModal}>Cancelar</button>
                <button type="submit" className="flex-1 py-3 rounded-lg font-medium text-[#111111] bg-[#e5e5e5] hover:bg-white transition-colors cursor-pointer">{editingId ? 'Guardar' : 'Añadir'}</button>
              </div>
            </form>
          </div>
        </div>
      )}
    </div>
  );
};

export default Clientes;


##Parte 4
import React from 'react';
import { useAuth } from '../context/AuthContext';
import { ArrowRight, Package, Users, ShoppingCart } from 'lucide-react';
import { Link } from 'react-router-dom';

const Dashboard = () => {
  const { user } = useAuth();

  return (
    <div className="animate-fade-in">
      <header className="mb-8">
        <h1 className="text-3xl font-semibold mb-2">Hola, {user?.firstName}</h1>
        <p className="text-[#888888]">Bienvenido al panel de administración de TuTi Store.</p>
      </header>

      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
        
        {/* Card Productos */}
        <div className="glass p-7 relative overflow-hidden">
          <div className="absolute -top-5 -right-5 w-24 h-24 rounded-full bg-gradient-to-br from-white/10 to-transparent"></div>
          <Package size={32} className="text-[#e5e5e5] mb-4" />
          <h3 className="text-lg font-semibold mb-3">Gestión de Productos</h3>
          <p className="text-[#888888] mb-5 leading-relaxed text-sm">Revisa el catálogo de productos disponibles en la tienda TuTi.</p>
          <Link to="/dashboard/productos" className="inline-flex items-center gap-2 text-[#e5e5e5] font-medium hover:text-white transition-colors text-sm">
            Ir a Productos <ArrowRight size={16} />
          </Link>
        </div>

        {/* Card Clientes */}
        <div className="glass p-7 relative overflow-hidden">
          <div className="absolute -top-5 -right-5 w-24 h-24 rounded-full bg-gradient-to-br from-[rgba(163,230,53,0.15)] to-transparent"></div>
          <Users size={32} className="text-[#a3e635] mb-4" />
          <h3 className="text-lg font-semibold mb-3">Gestión de Clientes</h3>
          <p className="text-[#888888] mb-5 leading-relaxed text-sm">Controla los usuarios registrados en la plataforma.</p>
          <Link to="/dashboard/clientes" className="inline-flex items-center gap-2 text-[#a3e635] font-medium hover:brightness-125 transition-all text-sm">
            Ir a Clientes <ArrowRight size={16} />
          </Link>
        </div>

        {/* Card Pedidos */}
        <div className="glass p-7 relative overflow-hidden">
          <div className="absolute -top-5 -right-5 w-24 h-24 rounded-full bg-gradient-to-br from-[rgba(251,191,36,0.15)] to-transparent"></div>
          <ShoppingCart size={32} className="text-[#fbbf24] mb-4" />
          <h3 className="text-lg font-semibold mb-3">Gestión de Pedidos</h3>
          <p className="text-[#888888] mb-5 leading-relaxed text-sm">Administra los carritos de compras y pedidos recientes.</p>
          <Link to="/dashboard/pedidos" className="inline-flex items-center gap-2 text-[#fbbf24] font-medium hover:brightness-125 transition-all text-sm">
            Ir a Pedidos <ArrowRight size={16} />
          </Link>
        </div>

      </div>
    </div>
  );
};

export default Dashboard;

##Parte 5 
import React, { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';
import api from '../api';
import { LogIn, User, Lock } from 'lucide-react';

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
    <div className="flex items-center justify-center min-h-screen bg-gradient-to-br from-[#111111] to-[#1a1a1a]">
      <div className="glass p-10 w-full max-w-md text-center animate-fade-in">
        <div className="mb-8">
          <div className="inline-flex p-4 rounded-full bg-white/[0.06] mb-4">
            <LogIn size={40} className="text-[#e5e5e5]" />
          </div>
          <h2 className="text-2xl font-semibold mb-2">Bienvenido a TuTi</h2>
          <p className="text-[#888888]">Inicia sesión con credenciales DummyJSON</p>
        </div>

        {error && (
          <div className="bg-[rgba(248,113,113,0.1)] text-[#f87171] px-4 py-3 rounded-lg mb-6 text-sm border border-[rgba(248,113,113,0.2)]">
            {error}
          </div>
        )}

        <form onSubmit={handleSubmit} className="text-left">
          <div className="mb-5">
            <label className="block mb-2 text-sm text-[#888888] font-medium">Usuario</label>
            <div className="relative">
              <div className="absolute top-1/2 -translate-y-1/2 left-3 text-[#666666]">
                <User size={18} />
              </div>
              <input
                type="text"
                className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] pl-10 pr-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors"
                placeholder="emilys"
                value={username}
                onChange={(e) => setUsername(e.target.value)}
                required
              />
            </div>
          </div>

          <div className="mb-5">
            <label className="block mb-2 text-sm text-[#888888] font-medium">Contraseña</label>
            <div className="relative">
              <div className="absolute top-1/2 -translate-y-1/2 left-3 text-[#666666]">
                <Lock size={18} />
              </div>
              <input
                type="password"
                className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] pl-10 pr-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors"
                placeholder="emilyspass"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                required
              />
            </div>
          </div>

          <button
            type="submit"
            className="w-full mt-3 py-3 rounded-lg font-medium text-[#111111] bg-[#e5e5e5] hover:bg-white transition-colors cursor-pointer disabled:opacity-50"
            disabled={loading}
          >
            {loading ? 'Iniciando...' : 'Iniciar Sesión'}
          </button>
        </form>
      </div>
    </div>
  );
};

export default Login;

##Parte 6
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
      // Para simplificar la edición en este mock, usamos el primer producto del carrito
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
    
    // Buscar el producto seleccionado para calcular totales
    const product = availableProducts.find(p => p.id === Number(formData.productId));
    if (!product) return alert('Por favor, selecciona un producto válido.');

    const qty = Number(formData.quantity);
    const total = product.price * qty;
    const discountedTotal = Number((total * 0.9).toFixed(2)); // Mock 10% descuento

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
    <div className="animate-fade-in">
      <div className="flex justify-between items-center mb-8">
        <div>
          <h1 className="text-2xl font-semibold mb-1">Pedidos</h1>
          <p className="text-[#888888] text-sm">Listado de carritos de compras (Mock CRUD)</p>
        </div>
        <button
          className="px-5 py-2.5 rounded-lg font-medium text-[#111111] bg-[#e5e5e5] hover:bg-white transition-colors cursor-pointer text-sm"
          onClick={() => openModal()}
        >
          + Nuevo Pedido
        </button>
      </div>

      <div className="glass p-1">
        {loading ? (
          <div className="py-12 text-center text-[#888888]">Cargando pedidos...</div>
        ) : (
          <div className="overflow-x-auto rounded-xl">
            <table className="w-full text-left">
              <thead>
                <tr>
                  <th className="uppercase text-xs font-semibold text-[#666666] tracking-wider p-4 border-b border-white/[0.06] bg-white/[0.02]">ID Pedido</th>
                  <th className="uppercase text-xs font-semibold text-[#666666] tracking-wider p-4 border-b border-white/[0.06] bg-white/[0.02]">ID Usuario</th>
                  <th className="uppercase text-xs font-semibold text-[#666666] tracking-wider p-4 border-b border-white/[0.06] bg-white/[0.02]">Productos</th>
                  <th className="uppercase text-xs font-semibold text-[#666666] tracking-wider p-4 border-b border-white/[0.06] bg-white/[0.02]">Cantidad</th>
                  <th className="uppercase text-xs font-semibold text-[#666666] tracking-wider p-4 border-b border-white/[0.06] bg-white/[0.02]">Precio Original</th>
                  <th className="uppercase text-xs font-semibold text-[#666666] tracking-wider p-4 border-b border-white/[0.06] bg-white/[0.02]">Con Descuento</th>
                  <th className="uppercase text-xs font-semibold text-[#666666] tracking-wider p-4 border-b border-white/[0.06] bg-white/[0.02]">Acciones</th>
                </tr>
              </thead>
              <tbody>
                {pedidos.map(pedido => (
                  <tr key={pedido.id} className="hover:bg-white/[0.02] transition-colors">
                    <td className="p-4 border-b border-white/[0.04] text-sm font-semibold text-[#e5e5e5]">#{pedido.id}</td>
                    <td className="p-4 border-b border-white/[0.04] text-sm text-[#888888]">{pedido.userId}</td>
                    <td className="p-4 border-b border-white/[0.04] text-sm text-[#888888] max-w-[200px] truncate" title={pedido.products?.map(p => p.title).join(', ')}>
                      {pedido.products?.map(p => p.title).join(', ') || 'N/A'}
                    </td>
                    <td className="p-4 border-b border-white/[0.04] text-sm text-[#888888]">{pedido.totalQuantity}</td>
                    <td className="p-4 border-b border-white/[0.04] text-sm line-through text-[#666666]">${pedido.total}</td>
                    <td className="p-4 border-b border-white/[0.04] text-sm font-semibold text-[#a3e635]">${pedido.discountedTotal}</td>
                    <td className="p-4 border-b border-white/[0.04] text-sm">
                      <button className="text-xs px-3 py-1.5 rounded-lg bg-white/[0.06] text-[#e5e5e5] hover:bg-white/[0.12] transition-colors cursor-pointer mr-2" onClick={() => openModal(pedido)}>Editar</button>
                      <button className="text-xs px-3 py-1.5 rounded-lg bg-[rgba(248,113,113,0.1)] text-[#f87171] hover:bg-[rgba(248,113,113,0.2)] transition-colors cursor-pointer" onClick={() => handleDelete(pedido.id)}>Eliminar</button>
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
        <div className="fixed inset-0 bg-black/60 backdrop-blur-sm flex items-center justify-center z-50">
          <div className="glass w-full max-w-lg p-8 animate-fade-in">
            <h2 className="text-xl font-semibold mb-6">{editingId ? 'Editar Pedido' : 'Nuevo Pedido'}</h2>
            <form onSubmit={handleSubmit}>
              <div className="mb-4">
                <label className="block mb-2 text-sm text-[#888888] font-medium">ID del Usuario</label>
                <input type="number" name="userId" className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] px-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors" value={formData.userId} onChange={handleInputChange} required />
              </div>
              
              <div className="mb-4">
                <label className="block mb-2 text-sm text-[#888888] font-medium">Producto</label>
                <select 
                  name="productId" 
                  className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] px-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors [&>option]:bg-[#1a1a1a]"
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
                <label className="block mb-2 text-sm text-[#888888] font-medium">Cantidad</label>
                <input type="number" min="1" name="quantity" className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] px-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors" value={formData.quantity} onChange={handleInputChange} required />
              </div>
              
              <p className="text-[#666666] text-xs mt-2 mb-2">* El total y descuento (10%) se calcularán automáticamente basados en el precio del producto.</p>
              
              <div className="flex gap-3 mt-6">
                <button type="button" className="flex-1 py-3 rounded-lg bg-white/[0.06] text-[#e5e5e5] hover:bg-white/[0.12] transition-colors cursor-pointer font-medium" onClick={closeModal}>Cancelar</button>
                <button type="submit" className="flex-1 py-3 rounded-lg font-medium text-[#111111] bg-[#e5e5e5] hover:bg-white transition-colors cursor-pointer">{editingId ? 'Guardar' : 'Crear'}</button>
              </div>
            </form>
          </div>
        </div>
      )}
    </div>
  );
};

export default Pedidos;



##Parte 7 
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

  // Handlers del formulario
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
    if(window.confirm('¿Estás seguro de eliminar este producto?')) {
      setProductos(productos.filter(p => p.id !== id));
    }
  };

  return (
    <div className="animate-fade-in">
      <div className="flex justify-between items-center mb-8">
        <div>
          <h1 className="text-2xl font-semibold mb-1">Productos</h1>
          <p className="text-[#888888] text-sm">Catálogo de productos (Mock CRUD)</p>
        </div>
        <button
          className="px-5 py-2.5 rounded-lg font-medium text-[#111111] bg-[#e5e5e5] hover:bg-white transition-colors cursor-pointer text-sm"
          onClick={() => openModal()}
        >
          + Nuevo Producto
        </button>
      </div>

      {loading ? (
        <div className="py-12 text-center text-[#888888]">Cargando productos...</div>
      ) : (
        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5">
          {productos.map(producto => (
            <div key={producto.id} className="glass overflow-hidden flex flex-col">
              <div className="h-48 bg-white/[0.03] flex items-center justify-center p-4">
                <img src={producto.thumbnail} alt={producto.title} className="max-w-full max-h-full object-contain" />
              </div>
              <div className="p-5 flex-1 flex flex-col">
                <div className="flex justify-between items-start mb-2">
                  <h3 className="text-sm font-semibold leading-tight">{producto.title}</h3>
                  <span className="bg-[rgba(163,230,53,0.1)] text-[#a3e635] text-xs font-semibold px-2 py-0.5 rounded ml-2 whitespace-nowrap">
                    ${producto.price}
                  </span>
                </div>
                <p className="text-[#888888] text-xs flex-1 mb-3 leading-relaxed">
                  {producto.description.substring(0, 80)}...
                </p>
                <div className="flex justify-between text-xs text-[#666666] mb-4">
                  <span>Stock: {producto.stock}</span>
                  <span>⭐ {producto.rating}</span>
                </div>
                <div className="flex gap-2 mt-auto">
                  <button
                    className="flex-1 py-2 text-xs rounded-lg bg-white/[0.06] text-[#e5e5e5] hover:bg-white/[0.12] transition-colors cursor-pointer"
                    onClick={() => openModal(producto)}
                  >
                    Editar
                  </button>
                  <button
                    className="flex-1 py-2 text-xs rounded-lg bg-[rgba(248,113,113,0.1)] text-[#f87171] hover:bg-[rgba(248,113,113,0.2)] transition-colors cursor-pointer"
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
        <div className="fixed inset-0 bg-black/60 backdrop-blur-sm flex items-center justify-center z-50">
          <div className="glass w-full max-w-lg p-8 animate-fade-in">
            <h2 className="text-xl font-semibold mb-6">{editingId ? 'Editar Producto' : 'Añadir Producto'}</h2>
            <form onSubmit={handleSubmit}>
              <div className="mb-4">
                <label className="block mb-2 text-sm text-[#888888] font-medium">Título</label>
                <input type="text" name="title" className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] px-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors" value={formData.title} onChange={handleInputChange} required />
              </div>
              <div className="flex gap-4">
                <div className="mb-4 flex-1">
                  <label className="block mb-2 text-sm text-[#888888] font-medium">Precio ($)</label>
                  <input type="number" step="0.01" name="price" className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] px-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors" value={formData.price} onChange={handleInputChange} required />
                </div>
                <div className="mb-4 flex-1">
                  <label className="block mb-2 text-sm text-[#888888] font-medium">Stock</label>
                  <input type="number" name="stock" className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] px-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors" value={formData.stock} onChange={handleInputChange} required />
                </div>
              </div>
              <div className="mb-4">
                <label className="block mb-2 text-sm text-[#888888] font-medium">Descripción</label>
                <textarea name="description" rows="3" className="w-full bg-white/[0.04] border border-white/[0.08] text-[#fafafa] px-4 py-3 rounded-lg focus:outline-none focus:border-white/20 transition-colors resize-none" value={formData.description} onChange={handleInputChange} required></textarea>
              </div>
              <div className="flex gap-3 mt-6">
                <button type="button" className="flex-1 py-3 rounded-lg bg-white/[0.06] text-[#e5e5e5] hover:bg-white/[0.12] transition-colors cursor-pointer font-medium" onClick={closeModal}>Cancelar</button>
                <button type="submit" className="flex-1 py-3 rounded-lg font-medium text-[#111111] bg-[#e5e5e5] hover:bg-white transition-colors cursor-pointer">{editingId ? 'Guardar Cambios' : 'Añadir'}</button>
              </div>
            </form>
          </div>
        </div>
      )}
    </div>
  );
};

export default Productos;

##Parte 8
import axios from 'axios';

const api = axios.create({
  baseURL: 'https://dummyjson.com',
});

// Interceptor para agregar token (opcional, dummyjson permite GETs sin token)
api.interceptors.request.use((config) => {
  const user = JSON.parse(localStorage.getItem('user'));
  if (user && user.token) {
    config.headers.Authorization = `Bearer ${user.token}`;
  }
  return config;
});

export default api;


##Parte 9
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
        }
      >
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


##Parte 10
      "name": "fronted-tuti",
      "version": "0.0.0",
      "dependencies": {
        "axios": "^1.19.0",
        "lucide-react": "^1.28.0",
        "react": "^19.2.8",
        "react-dom": "^19.2.8",
        "react-router-dom": "^7.18.2"
      },
      "devDependencies": {
        "@tailwindcss/vite": "^4.3.3",
        "@types/react": "^19.2.17",
        "@types/react-dom": "^19.2.3",
        "@vitejs/plugin-react": "^6.0.4",
        "oxlint": "^1.75.0",
        "tailwindcss": "^4.3.3",
        "vite": "^8.2.0"
      }

##Parte 12
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}

