# Proyecto_BasesDatos


#Parte 1
import React, { createContext, useState, useEffect, useContext } from 'react';

const AuthContext = createContext();

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);

  useEffect(() => {
    const storedUser = localStorage.getItem('user');
    if (storedUser) {
      setUser(JSON.parse(storedUser));
    }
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
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
};

export const useAuth = () => useContext(AuthContext);

#Parte 2
import React from 'react';
import { Outlet, Link, useNavigate, useLocation } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';
import { LayoutDashboard, Users, UserCog, Ticket, LogOut } from 'lucide-react';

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
    { path: '/dashboard/clientes', label: 'Clientes', icon: <Users size={20} /> },
    { path: '/dashboard/tecnicos', label: 'Técnicos', icon: <UserCog size={20} /> },
    { path: '/dashboard/tickets', label: 'Tickets', icon: <Ticket size={20} /> },
  ];

  return (
    <div style={{ display: 'flex', minHeight: '100vh', backgroundColor: 'var(--bg-color)' }}>
      {/* Sidebar */}
      <aside className="glass-panel" style={{ width: '260px', margin: '1rem', display: 'flex', flexDirection: 'column', borderRadius: '16px' }}>
        <div style={{ padding: '2rem 1.5rem', borderBottom: '1px solid var(--glass-border)' }}>
          <h2 style={{ fontSize: '1.25rem', display: 'flex', alignItems: 'center', gap: '0.75rem' }}>
            <div style={{ width: '10px', height: '10px', borderRadius: '50%', backgroundColor: 'var(--accent-color)', boxShadow: '0 0 10px var(--accent-color)' }}></div>
            Sistema Tickets
          </h2>
        </div>
        
        <div style={{ padding: '1.5rem 1rem', display: 'flex', flexDirection: 'column', gap: '0.5rem', flex: 1 }}>
          {navItems.map((item) => {
            const isActive = location.pathname === item.path;
            return (
              <Link
                key={item.path}
                to={item.path}
                style={{
                  display: 'flex',
                  alignItems: 'center',
                  gap: '0.75rem',
                  padding: '0.875rem 1rem',
                  borderRadius: '8px',
                  textDecoration: 'none',
                  color: isActive ? 'white' : 'var(--text-secondary)',
                  backgroundColor: isActive ? 'rgba(59, 130, 246, 0.1)' : 'transparent',
                  fontWeight: isActive ? '500' : '400',
                  borderLeft: isActive ? '3px solid var(--accent-color)' : '3px solid transparent',
                  transition: 'var(--transition)'
                }}
              >
                {React.cloneElement(item.icon, { color: isActive ? 'var(--accent-color)' : 'currentColor' })}
                {item.label}
              </Link>
            );
          })}
        </div>

        <div style={{ padding: '1.5rem', borderTop: '1px solid var(--glass-border)' }}>
          <div style={{ marginBottom: '1rem', display: 'flex', alignItems: 'center', gap: '0.75rem' }}>
            <div style={{ width: '36px', height: '36px', borderRadius: '50%', backgroundColor: 'var(--accent-color)', display: 'flex', alignItems: 'center', justifyContent: 'center', fontWeight: 'bold' }}>
              {user?.nombre?.charAt(0) || 'U'}
            </div>
            <div>
              <div style={{ fontSize: '0.9rem', fontWeight: '500' }}>{user?.nombre}</div>
              <div style={{ fontSize: '0.75rem', color: 'var(--text-secondary)' }}>Administrador</div>
            </div>
          </div>
          <button 
            onClick={handleLogout}
            style={{ display: 'flex', alignItems: 'center', gap: '0.5rem', width: '100%', padding: '0.75rem', borderRadius: '8px', border: 'none', backgroundColor: 'rgba(239, 68, 68, 0.1)', color: 'var(--danger-color)', cursor: 'pointer', transition: 'var(--transition)', fontWeight: '500' }}
          >
            <LogOut size={18} />
            Cerrar Sesión
          </button>
        </div>
      </aside>

      {/* Main Content */}
      <main style={{ flex: 1, padding: '2rem 2rem 2rem 1rem', overflowY: 'auto' }}>
        <Outlet />
      </main>
    </div>
  );
};

export default DashboardLayout;

#Parte 3
import React, { useState, useEffect } from 'react';
import api from '../api';
import { Plus, Edit2, Trash2, X } from 'lucide-react';

const Clientes = () => {
  const [clientes, setClientes] = useState([]);
  const [loading, setLoading] = useState(true);
  const [modalOpen, setModalOpen] = useState(false);
  
  const initialFormState = { 
    id: '', 
    nombre: '', 
    apellido: '', 
    cedula: '', 
    fecha_nacimiento: '', 
    ciudad: '', 
    direccion: '', 
    telefono: '', 
    email: '', 
    dependencia: '' 
  };
  
  const [formData, setFormData] = useState(initialFormState);

  const fetchClientes = async () => {
    try {
      const response = await api.get('/clientes');
      setClientes(response.data);
    } catch (error) {
      console.error('Error fetching clientes:', error);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchClientes();
  }, []);

  const openModal = (cliente = null) => {
    if (cliente) {
      setFormData(cliente);
    } else {
      setFormData(initialFormState);
    }
    setModalOpen(true);
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      if (formData.id) {
        await api.put(`/clientes/${formData.id}`, formData);
      } else {
        const { id, ...dataToCreate } = formData;
        await api.post('/clientes', dataToCreate);
      }
      setModalOpen(false);
      fetchClientes();
    } catch (error) {
      console.error('Error saving cliente:', error);
      alert('Hubo un error al guardar: ' + (error.response?.data?.message || error.message));
    }
  };

  const handleDelete = async (id) => {
    if (window.confirm('¿Estás seguro de eliminar este cliente?')) {
      try {
        await api.delete(`/clientes/${id}`);
        fetchClientes();
      } catch (error) {
        console.error('Error deleting cliente:', error);
        alert('Hubo un error al eliminar');
      }
    }
  };

  const handleChange = (e) => {
    setFormData({ ...formData, [e.target.name]: e.target.value });
  };

  return (
    <div style={{ animation: 'modalEnter 0.4s ease-out' }}>
      <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center', marginBottom: '2rem' }}>
        <div>
          <h1 style={{ fontSize: '1.75rem', marginBottom: '0.5rem' }}>Clientes</h1>
          <p className="text-muted">Gestión de base de datos de clientes</p>
        </div>
        <button className="btn btn-primary" onClick={() => openModal()}>
          <Plus size={18} /> Nuevo Cliente
        </button>
      </div>

      <div className="glass-panel" style={{ padding: '1rem' }}>
        {loading ? (
          <div style={{ padding: '2rem', textAlign: 'center', color: 'var(--text-secondary)' }}>Cargando...</div>
        ) : (
          <div className="table-container">
            <table>
              <thead>
                <tr>
                  <th>Cédula</th>
                  <th>Nombre</th>
                  <th>Apellido</th>
                  <th>Email</th>
                  <th>Dependencia</th>
                  <th style={{ textAlign: 'right' }}>Acciones</th>
                </tr>
              </thead>
              <tbody>
                {clientes.length > 0 ? (
                  clientes.map((c) => (
                    <tr key={c.id}>
                      <td>{c.cedula}</td>
                      <td>{c.nombre}</td>
                      <td>{c.apellido}</td>
                      <td>{c.email}</td>
                      <td>{c.dependencia}</td>
                      <td style={{ textAlign: 'right' }}>
                        <button 
                          onClick={() => openModal(c)}
                          style={{ background: 'transparent', border: 'none', color: 'var(--accent-color)', cursor: 'pointer', marginRight: '1rem' }}>
                          <Edit2 size={18} />
                        </button>
                        <button 
                          onClick={() => handleDelete(c.id)}
                          style={{ background: 'transparent', border: 'none', color: 'var(--danger-color)', cursor: 'pointer' }}>
                          <Trash2 size={18} />
                        </button>
                      </td>
                    </tr>
                  ))
                ) : (
                  <tr>
                    <td colSpan="6" style={{ textAlign: 'center', padding: '2rem', color: 'var(--text-secondary)' }}>No hay clientes registrados</td>
                  </tr>
                )}
              </tbody>
            </table>
          </div>
        )}
      </div>

      {modalOpen && (
        <div className="modal-overlay">
          <div className="glass-panel modal-content" style={{ maxWidth: '700px' }}>
            <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center', marginBottom: '1.5rem' }}>
              <h3 style={{ fontSize: '1.25rem' }}>{formData.id ? 'Editar Cliente' : 'Nuevo Cliente'}</h3>
              <button onClick={() => setModalOpen(false)} style={{ background: 'transparent', border: 'none', color: 'var(--text-secondary)', cursor: 'pointer' }}>
                <X size={20} />
              </button>
            </div>

            <form onSubmit={handleSubmit}>
              <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '1rem' }}>
                <div className="form-group">
                  <label className="form-label">Cédula</label>
                  <input type="text" name="cedula" className="form-input" value={formData.cedula} onChange={handleChange} required />
                </div>
                <div className="form-group">
                  <label className="form-label">Email</label>
                  <input type="email" name="email" className="form-input" value={formData.email} onChange={handleChange} required />
                </div>
                
                <div className="form-group">
                  <label className="form-label">Nombre</label>
                  <input type="text" name="nombre" className="form-input" value={formData.nombre} onChange={handleChange} required />
                </div>
                <div className="form-group">
                  <label className="form-label">Apellido</label>
                  <input type="text" name="apellido" className="form-input" value={formData.apellido} onChange={handleChange} required />
                </div>

                <div className="form-group">
                  <label className="form-label">Fecha de Nacimiento</label>
                  <input type="date" name="fecha_nacimiento" className="form-input" value={formData.fecha_nacimiento} onChange={handleChange} required />
                </div>
                <div className="form-group">
                  <label className="form-label">Teléfono</label>
                  <input type="text" name="telefono" className="form-input" value={formData.telefono} onChange={handleChange} required />
                </div>

                <div className="form-group">
                  <label className="form-label">Ciudad</label>
                  <input type="text" name="ciudad" className="form-input" value={formData.ciudad} onChange={handleChange} required />
                </div>
                <div className="form-group">
                  <label className="form-label">Dirección</label>
                  <input type="text" name="direccion" className="form-input" value={formData.direccion} onChange={handleChange} required />
                </div>

                <div className="form-group" style={{ gridColumn: 'span 2' }}>
                  <label className="form-label">Dependencia</label>
                  <input type="text" name="dependencia" className="form-input" value={formData.dependencia} onChange={handleChange} required />
                </div>
              </div>

              <div style={{ display: 'flex', justifyContent: 'flex-end', gap: '1rem', marginTop: '2rem' }}>
                <button type="button" className="btn" style={{ background: 'rgba(255,255,255,0.1)', color: 'white' }} onClick={() => setModalOpen(false)}>
                  Cancelar
                </button>
                <button type="submit" className="btn btn-primary">
                  {formData.id ? 'Actualizar' : 'Guardar'}
                </button>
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
import { ArrowRight } from 'lucide-react';
import { Link } from 'react-router-dom';

const Dashboard = () => {
  const { user } = useAuth();

  return (
    <div style={{ animation: 'modalEnter 0.4s ease-out' }}>
      <header style={{ marginBottom: '2rem' }}>
        <h1 style={{ fontSize: '2rem', marginBottom: '0.5rem' }}>Hola, {user?.nombre || 'Usuario'}</h1>
        <p className="text-muted">Bienvenido al panel de administración del Sistema de Tickets.</p>
      </header>

      <div style={{ display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(300px, 1fr))', gap: '1.5rem' }}>
        
        {/* Card 1 */}
        <div className="glass-panel" style={{ padding: '2rem', position: 'relative', overflow: 'hidden' }}>
          <div style={{ position: 'absolute', top: '-20px', right: '-20px', width: '100px', height: '100px', borderRadius: '50%', background: 'linear-gradient(135deg, rgba(59, 130, 246, 0.2) 0%, rgba(59, 130, 246, 0) 100%)' }}></div>
          <h3 style={{ fontSize: '1.25rem', marginBottom: '1rem' }}>Gestión de Clientes</h3>
          <p className="text-muted" style={{ marginBottom: '1.5rem', lineHeight: '1.5' }}>Administra la base de datos de clientes, registra nuevos y mantén su información actualizada.</p>
          <Link to="/dashboard/clientes" style={{ display: 'inline-flex', alignItems: 'center', gap: '0.5rem', color: 'var(--accent-color)', textDecoration: 'none', fontWeight: '500' }}>
            Ir a Clientes <ArrowRight size={16} />
          </Link>
        </div>

        {/* Card 2 */}
        <div className="glass-panel" style={{ padding: '2rem', position: 'relative', overflow: 'hidden' }}>
          <div style={{ position: 'absolute', top: '-20px', right: '-20px', width: '100px', height: '100px', borderRadius: '50%', background: 'linear-gradient(135deg, rgba(16, 185, 129, 0.2) 0%, rgba(16, 185, 129, 0) 100%)' }}></div>
          <h3 style={{ fontSize: '1.25rem', marginBottom: '1rem' }}>Gestión de Técnicos</h3>
          <p className="text-muted" style={{ marginBottom: '1.5rem', lineHeight: '1.5' }}>Controla el personal técnico disponible para la asignación de tickets y soporte.</p>
          <Link to="/dashboard/tecnicos" style={{ display: 'inline-flex', alignItems: 'center', gap: '0.5rem', color: 'var(--accent-color)', textDecoration: 'none', fontWeight: '500' }}>
            Ir a Técnicos <ArrowRight size={16} />
          </Link>
        </div>

        {/* Card 3 */}
        <div className="glass-panel" style={{ padding: '2rem', position: 'relative', overflow: 'hidden' }}>
          <div style={{ position: 'absolute', top: '-20px', right: '-20px', width: '100px', height: '100px', borderRadius: '50%', background: 'linear-gradient(135deg, rgba(245, 158, 11, 0.2) 0%, rgba(245, 158, 11, 0) 100%)' }}></div>
          <h3 style={{ fontSize: '1.25rem', marginBottom: '1rem' }}>Sistema de Tickets</h3>
          <p className="text-muted" style={{ marginBottom: '1.5rem', lineHeight: '1.5' }}>Crea, visualiza y administra los tickets de soporte asignándolos a clientes y técnicos.</p>
          <Link to="/dashboard/tickets" style={{ display: 'inline-flex', alignItems: 'center', gap: '0.5rem', color: 'var(--accent-color)', textDecoration: 'none', fontWeight: '500' }}>
            Ir a Tickets <ArrowRight size={16} />
          </Link>
        </div>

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
import { LogIn, User, Lock } from 'lucide-react';

const Login = () => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);
  const { login } = useAuth();
  const navigate = useNavigate();

  const handleSubmit = async (e) => {
    e.preventDefault();
    setError('');
    setLoading(true);

    try {
      const response = await api.post('/auth/login', { email, password });
      login(response.data.user);
      navigate('/dashboard');
    } catch (err) {
      setError(err.response?.data?.message || 'Error al iniciar sesión');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'center', minHeight: '100vh', background: 'linear-gradient(135deg, #0f172a 0%, #1e293b 100%)' }}>
      <div className="glass-panel" style={{ padding: '3rem', width: '100%', maxWidth: '420px', textAlign: 'center' }}>
        <div style={{ marginBottom: '2rem' }}>
          <div style={{ display: 'inline-flex', padding: '1rem', borderRadius: '50%', background: 'rgba(59, 130, 246, 0.1)', marginBottom: '1rem' }}>
            <LogIn size={40} color="var(--accent-color)" />
          </div>
          <h2 style={{ fontSize: '1.75rem', marginBottom: '0.5rem' }}>Bienvenido de nuevo</h2>
          <p className="text-muted">Inicia sesión para continuar al sistema</p>
        </div>

        {error && (
          <div style={{ backgroundColor: 'rgba(239, 68, 68, 0.1)', color: 'var(--danger-color)', padding: '0.75rem', borderRadius: '8px', marginBottom: '1.5rem', fontSize: '0.9rem', border: '1px solid rgba(239, 68, 68, 0.2)' }}>
            {error}
          </div>
        )}

        <form onSubmit={handleSubmit} style={{ textAlign: 'left' }}>
          <div className="form-group">
            <label className="form-label">Correo Electrónico</label>
            <div style={{ position: 'relative' }}>
              <div style={{ position: 'absolute', top: '50%', transform: 'translateY(-50%)', left: '12px', color: 'var(--text-secondary)' }}>
                <User size={18} />
              </div>
              <input
                type="email"
                className="form-input"
                style={{ width: '100%', paddingLeft: '2.5rem' }}
                placeholder="tu@email.com"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                required
              />
            </div>
          </div>

          <div className="form-group">
            <label className="form-label">Contraseña</label>
            <div style={{ position: 'relative' }}>
              <div style={{ position: 'absolute', top: '50%', transform: 'translateY(-50%)', left: '12px', color: 'var(--text-secondary)' }}>
                <Lock size={18} />
              </div>
              <input
                type="password"
                className="form-input"
                style={{ width: '100%', paddingLeft: '2.5rem' }}
                placeholder="••••••••"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                required
              />
            </div>
          </div>

          <button type="submit" className="btn btn-primary" style={{ width: '100%', marginTop: '1rem' }} disabled={loading}>
            {loading ? 'Iniciando...' : 'Iniciar Sesión'}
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
import { Plus, Edit2, Trash2, X } from 'lucide-react';

const Tecnicos = () => {
  const [tecnicos, setTecnicos] = useState([]);
  const [loading, setLoading] = useState(true);
  const [modalOpen, setModalOpen] = useState(false);
  
  const initialFormState = { 
    id: '', 
    nombre: '', 
    apellido: '', 
    cedula: '', 
    fecha_nacimiento: '', 
    ciudad: '', 
    direccion: '', 
    telefono: '', 
    email: '', 
    genero: '' 
  };
  
  const [formData, setFormData] = useState(initialFormState);

  const fetchTecnicos = async () => {
    try {
      const response = await api.get('/tecnicos');
      setTecnicos(response.data);
    } catch (error) {
      console.error('Error fetching tecnicos:', error);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchTecnicos();
  }, []);

  const openModal = (tecnico = null) => {
    if (tecnico) {
      setFormData(tecnico);
    } else {
      setFormData(initialFormState);
    }
    setModalOpen(true);
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      if (formData.id) {
        await api.put(`/tecnicos/${formData.id}`, formData);
      } else {
        const { id, ...dataToCreate } = formData;
        await api.post('/tecnicos', dataToCreate);
      }
      setModalOpen(false);
      fetchTecnicos();
    } catch (error) {
      console.error('Error saving tecnico:', error);
      alert('Hubo un error al guardar: ' + (error.response?.data?.message || error.message));
    }
  };

  const handleDelete = async (id) => {
    if (window.confirm('¿Estás seguro de eliminar este técnico?')) {
      try {
        await api.delete(`/tecnicos/${id}`);
        fetchTecnicos();
      } catch (error) {
        console.error('Error deleting tecnico:', error);
        alert('Hubo un error al eliminar');
      }
    }
  };

  const handleChange = (e) => {
    setFormData({ ...formData, [e.target.name]: e.target.value });
  };

  return (
    <div style={{ animation: 'modalEnter 0.4s ease-out' }}>
      <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center', marginBottom: '2rem' }}>
        <div>
          <h1 style={{ fontSize: '1.75rem', marginBottom: '0.5rem' }}>Técnicos</h1>
          <p className="text-muted">Gestión del personal técnico</p>
        </div>
        <button className="btn btn-primary" onClick={() => openModal()}>
          <Plus size={18} /> Nuevo Técnico
        </button>
      </div>

      <div className="glass-panel" style={{ padding: '1rem' }}>
        {loading ? (
          <div style={{ padding: '2rem', textAlign: 'center', color: 'var(--text-secondary)' }}>Cargando...</div>
        ) : (
          <div className="table-container">
            <table>
              <thead>
                <tr>
                  <th>Cédula</th>
                  <th>Nombre</th>
                  <th>Apellido</th>
                  <th>Email</th>
                  <th>Género</th>
                  <th style={{ textAlign: 'right' }}>Acciones</th>
                </tr>
              </thead>
              <tbody>
                {tecnicos.length > 0 ? (
                  tecnicos.map((t) => (
                    <tr key={t.id}>
                      <td>{t.cedula}</td>
                      <td>{t.nombre}</td>
                      <td>{t.apellido}</td>
                      <td>{t.email}</td>
                      <td>{t.genero}</td>
                      <td style={{ textAlign: 'right' }}>
                        <button 
                          onClick={() => openModal(t)}
                          style={{ background: 'transparent', border: 'none', color: 'var(--accent-color)', cursor: 'pointer', marginRight: '1rem' }}>
                          <Edit2 size={18} />
                        </button>
                        <button 
                          onClick={() => handleDelete(t.id)}
                          style={{ background: 'transparent', border: 'none', color: 'var(--danger-color)', cursor: 'pointer' }}>
                          <Trash2 size={18} />
                        </button>
                      </td>
                    </tr>
                  ))
                ) : (
                  <tr>
                    <td colSpan="6" style={{ textAlign: 'center', padding: '2rem', color: 'var(--text-secondary)' }}>No hay técnicos registrados</td>
                  </tr>
                )}
              </tbody>
            </table>
          </div>
        )}
      </div>

      {modalOpen && (
        <div className="modal-overlay">
          <div className="glass-panel modal-content" style={{ maxWidth: '700px' }}>
            <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center', marginBottom: '1.5rem' }}>
              <h3 style={{ fontSize: '1.25rem' }}>{formData.id ? 'Editar Técnico' : 'Nuevo Técnico'}</h3>
              <button onClick={() => setModalOpen(false)} style={{ background: 'transparent', border: 'none', color: 'var(--text-secondary)', cursor: 'pointer' }}>
                <X size={20} />
              </button>
            </div>

            <form onSubmit={handleSubmit}>
              <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '1rem' }}>
                <div className="form-group">
                  <label className="form-label">Cédula</label>
                  <input type="text" name="cedula" className="form-input" value={formData.cedula} onChange={handleChange} required />
                </div>
                <div className="form-group">
                  <label className="form-label">Email</label>
                  <input type="email" name="email" className="form-input" value={formData.email} onChange={handleChange} required />
                </div>

                <div className="form-group">
                  <label className="form-label">Nombre</label>
                  <input type="text" name="nombre" className="form-input" value={formData.nombre} onChange={handleChange} required />
                </div>
                <div className="form-group">
                  <label className="form-label">Apellido</label>
                  <input type="text" name="apellido" className="form-input" value={formData.apellido} onChange={handleChange} required />
                </div>

                <div className="form-group">
                  <label className="form-label">Fecha de Nacimiento</label>
                  <input type="date" name="fecha_nacimiento" className="form-input" value={formData.fecha_nacimiento} onChange={handleChange} required />
                </div>
                <div className="form-group">
                  <label className="form-label">Teléfono</label>
                  <input type="text" name="telefono" className="form-input" value={formData.telefono} onChange={handleChange} required />
                </div>

                <div className="form-group">
                  <label className="form-label">Ciudad</label>
                  <input type="text" name="ciudad" className="form-input" value={formData.ciudad} onChange={handleChange} required />
                </div>
                <div className="form-group">
                  <label className="form-label">Dirección</label>
                  <input type="text" name="direccion" className="form-input" value={formData.direccion} onChange={handleChange} required />
                </div>

                <div className="form-group" style={{ gridColumn: 'span 2' }}>
                  <label className="form-label">Género</label>
                  <select name="genero" className="form-input" value={formData.genero} onChange={handleChange} required>
                    <option value="">Selecciona un género</option>
                    <option value="Masculino">Masculino</option>
                    <option value="Femenino">Femenino</option>
                    <option value="Otro">Otro</option>
                  </select>
                </div>
              </div>

              <div style={{ display: 'flex', justifyContent: 'flex-end', gap: '1rem', marginTop: '2rem' }}>
                <button type="button" className="btn" style={{ background: 'rgba(255,255,255,0.1)', color: 'white' }} onClick={() => setModalOpen(false)}>
                  Cancelar
                </button>
                <button type="submit" className="btn btn-primary">
                  {formData.id ? 'Actualizar' : 'Guardar'}
                </button>
              </div>
            </form>
          </div>
        </div>
      )}
    </div>
  );
};

export default Tecnicos;

#Parte 7
import React, { useState, useEffect } from 'react';
import api from '../api';
import { Plus, X } from 'lucide-react';

const Tickets = () => {
  const [tickets, setTickets] = useState([]);
  const [clientes, setClientes] = useState([]);
  const [tecnicos, setTecnicos] = useState([]);
  const [loading, setLoading] = useState(true);
  const [modalOpen, setModalOpen] = useState(false);
  const [formData, setFormData] = useState({ codigo: '', descripcion: '', id_cliente: '', id_tecnico: '' });

  const fetchData = async () => {
    try {
      const [resTickets, resClientes, resTecnicos] = await Promise.all([
        api.get('/tickets'),
        api.get('/clientes'),
        api.get('/tecnicos')
      ]);
      setTickets(resTickets.data);
      setClientes(resClientes.data);
      setTecnicos(resTecnicos.data);
    } catch (error) {
      console.error('Error fetching data:', error);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchData();
  }, []);

  const openModal = () => {
    setFormData({ codigo: '', descripcion: '', id_cliente: '', id_tecnico: '' });
    setModalOpen(true);
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      await api.post('/tickets', formData);
      setModalOpen(false);
      fetchData();
    } catch (error) {
      console.error('Error saving ticket:', error);
      alert('Hubo un error al guardar');
    }
  };

  return (
    <div style={{ animation: 'modalEnter 0.4s ease-out' }}>
      <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center', marginBottom: '2rem' }}>
        <div>
          <h1 style={{ fontSize: '1.75rem', marginBottom: '0.5rem' }}>Tickets</h1>
          <p className="text-muted">Registro de incidentes y asistencias</p>
        </div>
        <button className="btn btn-primary" onClick={openModal}>
          <Plus size={18} /> Nuevo Ticket
        </button>
      </div>

      <div className="glass-panel" style={{ padding: '1rem' }}>
        {loading ? (
          <div style={{ padding: '2rem', textAlign: 'center', color: 'var(--text-secondary)' }}>Cargando...</div>
        ) : (
          <div className="table-container">
            <table>
              <thead>
                <tr>
                  <th>Código</th>
                  <th>Descripción</th>
                  <th>Cliente</th>
                  <th>Técnico</th>
                </tr>
              </thead>
              <tbody>
                {tickets.length > 0 ? (
                  tickets.map((t) => (
                    <tr key={t.id}>
                      <td style={{ fontWeight: '500', color: 'var(--accent-color)' }}>{t.codigo}</td>
                      <td>{t.descripcion}</td>
                      <td>{t.Cliente ? `${t.Cliente.nombre} ${t.Cliente.apellido}` : t.id_cliente}</td>
                      <td>{t.Tecnico ? `${t.Tecnico.nombre} ${t.Tecnico.apellido}` : t.id_tecnico}</td>
                    </tr>
                  ))
                ) : (
                  <tr>
                    <td colSpan="4" style={{ textAlign: 'center', padding: '2rem', color: 'var(--text-secondary)' }}>No hay tickets registrados</td>
                  </tr>
                )}
              </tbody>
            </table>
          </div>
        )}
      </div>

      {modalOpen && (
        <div className="modal-overlay">
          <div className="glass-panel modal-content">
            <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center', marginBottom: '1.5rem' }}>
              <h3 style={{ fontSize: '1.25rem' }}>Nuevo Ticket</h3>
              <button onClick={() => setModalOpen(false)} style={{ background: 'transparent', border: 'none', color: 'var(--text-secondary)', cursor: 'pointer' }}>
                <X size={20} />
              </button>
            </div>

            <form onSubmit={handleSubmit}>
              <div className="form-group">
                <label className="form-label">Código</label>
                <input
                  type="text"
                  className="form-input"
                  value={formData.codigo}
                  onChange={(e) => setFormData({ ...formData, codigo: e.target.value })}
                  required
                />
              </div>
              <div className="form-group">
                <label className="form-label">Descripción</label>
                <textarea
                  className="form-input"
                  rows="3"
                  value={formData.descripcion}
                  onChange={(e) => setFormData({ ...formData, descripcion: e.target.value })}
                  required
                />
              </div>
              
              <div className="form-group">
                <label className="form-label">Cliente</label>
                <select 
                  className="form-input" 
                  value={formData.id_cliente}
                  onChange={(e) => setFormData({ ...formData, id_cliente: e.target.value })}
                  required
                >
                  <option value="">Seleccione un cliente</option>
                  {clientes.map(c => (
                    <option key={c.id} value={c.id}>{c.nombre} {c.apellido} - {c.cedula}</option>
                  ))}
                </select>
              </div>

              <div className="form-group">
                <label className="form-label">Técnico Asignado</label>
                <select 
                  className="form-input" 
                  value={formData.id_tecnico}
                  onChange={(e) => setFormData({ ...formData, id_tecnico: e.target.value })}
                  required
                >
                  <option value="">Seleccione un técnico</option>
                  {tecnicos.map(t => (
                    <option key={t.id} value={t.id}>{t.nombre} {t.apellido}</option>
                  ))}
                </select>
              </div>

              <div style={{ display: 'flex', justifyContent: 'flex-end', gap: '1rem', marginTop: '2rem' }}>
                <button type="button" className="btn" style={{ background: 'rgba(255,255,255,0.1)', color: 'white' }} onClick={() => setModalOpen(false)}>
                  Cancelar
                </button>
                <button type="submit" className="btn btn-primary">
                  Crear Ticket
                </button>
              </div>
            </form>
          </div>
        </div>
      )}
    </div>
  );
};

export default Tickets;

#Parte 8
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL;
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY;

export const supabase = createClient(supabaseUrl, supabaseAnonKey);

#Parte 9
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { AuthProvider, useAuth } from './context/AuthContext';
import Login from './pages/Login';
import DashboardLayout from './layouts/DashboardLayout';
import Dashboard from './pages/Dashboard';
import Clientes from './pages/Clientes';
import Tecnicos from './pages/Tecnicos';
import Tickets from './pages/Tickets';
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
        <Route path="clientes" element={<Clientes />} />
        <Route path="tecnicos" element={<Tecnicos />} />
        <Route path="tickets" element={<Tickets />} />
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

#Parte 10
      "name": "fronted-test",
      "version": "0.0.0",
      "dependencies": {
        "axios": "^1.19.0",
        "lucide-react": "^1.28.0",
        "react": "^19.2.8",
        "react-dom": "^19.2.8",
        "react-router-dom": "^7.18.2"
