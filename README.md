# cat-logoimport React, { useState, useMemo } from 'react';
import { ShoppingCart, Search, Plus, Minus, BookOpen, Send, X, CheckCircle, Sun, Tag } from 'lucide-react';

const App = () => {
  // Configuración de colores por categoría
  const categoryStyles = {
    "Poesía": {
      bg: "bg-rose-50",
      border: "border-rose-200",
      text: "text-rose-700",
      accent: "text-rose-600",
      button: "bg-rose-600 hover:bg-rose-700",
      badge: "border-rose-400"
    },
    "Narrativa": {
      bg: "bg-blue-50",
      border: "border-blue-200",
      text: "text-blue-700",
      accent: "text-blue-600",
      button: "bg-blue-600 hover:bg-blue-700",
      badge: "border-blue-400"
    },
    "Fantástica Ficción": {
      bg: "bg-purple-50",
      border: "border-purple-200",
      text: "text-purple-700",
      accent: "text-purple-600",
      button: "bg-purple-600 hover:bg-purple-700",
      badge: "border-purple-400"
    },
    "Autoconocimiento": {
      bg: "bg-emerald-50",
      border: "border-emerald-200",
      text: "text-emerald-700",
      accent: "text-emerald-600",
      button: "bg-emerald-600 hover:bg-emerald-700",
      badge: "border-emerald-400"
    },
    "Salud mental": {
      bg: "bg-amber-50",
      border: "border-amber-200",
      text: "text-amber-700",
      accent: "text-amber-600",
      button: "bg-amber-600 hover:bg-amber-700",
      badge: "border-amber-400"
    },
    "default": {
      bg: "bg-slate-50",
      border: "border-slate-200",
      text: "text-slate-700",
      accent: "text-indigo-600",
      button: "bg-indigo-600 hover:bg-indigo-700",
      badge: "border-indigo-400"
    }
  };

  const rawData = [
    { category: "Poesía", title: "Belli Gioconda - Escandalo De Miel", price: 25000 },
    { category: "Poesía", title: "Dalton Roque - Un Libro Levemente Odioso", price: 20000 },
    { category: "Poesía", title: "Dickinson Emily - 60 Poemas", price: 20000 },
    { category: "Poesía", title: "Juarroz, Roberto - Poesia Vertical - Antologia Esencial", price: 25000 },
    { category: "Poesía", title: "López Julián - Meteoro", price: 20000 },
    { category: "Poesía", title: "Pizarnik Alejandra - Extraccion De La Piedra De Locura", price: 20000 },
    { category: "Poesía", title: "Pizarnik Alejandra & León Ostrov- Cartas", price: 20000 },
    { category: "Poesía", title: "Pizarnik Alejandra - Poesía completa", price: 35000 },
    { category: "Poesía", title: "Plath. Sylvia - Ariel (edición bilingüe)", price: 25000 },
    { category: "Poesía", title: "Plath. Sylvia - Poesía completa", price: 35000 },
    { category: "Poesía", title: "Sexton Anne - Mi boca florece como un corte", price: 20000 },
    { category: "Poesía", title: "STORNI ALFONSINA - Poesias", price: 20000 },
    { category: "Poesía", title: "Vilariño Idea- Poesía completa", price: 30000 },
    { category: "Narrativa", title: "Abreu Andrea-Panza de burro", price: 20000 },
    { category: "Narrativa", title: "Adichie Chimamanda Ngozi - Algo alrededor de tu cuello", price: 25000 },
    { category: "Narrativa", title: "Almada Selva - Chicas Muertas", price: 20000 },
    { category: "Narrativa", title: "Almada Selva - Ladrilleros", price: 25000 },
    { category: "Narrativa", title: "Andruetto María Teresa-Cacería (cuentos)", price: 20000 },
    { category: "Narrativa", title: "Atwood Margaret- El cuento de la criada", price: 30000 },
    { category: "Narrativa", title: "Barrett Rafael - Cuentos Breves", price: 20000 },
    { category: "Narrativa", title: "Bazterrica Agustina-Cadáver Exquisito", price: 25000 },
    { category: "Narrativa", title: "Belli Gioconda - El país de las mujeres", price: 25000 },
    { category: "Narrativa", title: "Cabezón Cámara Gabriela - Las aventuras de la China Iron", price: 25000 },
    { category: "Narrativa", title: "Cabezón Cámara Gabriela - La virgen cabeza", price: 25000 },
    { category: "Narrativa", title: "Cabezón Cámara Gabriela - Las niñas del naranjel", price: 25000 },
    { category: "Narrativa", title: "Carrère Emmanuel- Yoga", price: 25000 },
    { category: "Narrativa", title: "Chris Kraus -AMO A DICK", price: 25000 },
    { category: "Narrativa", title: "Cortázar Julio- Rayuela", price: 35000 },
    { category: "Narrativa", title: "Dolores Reyes-cometierra", price: 20000 },
    { category: "Narrativa", title: "Dolores Reyes-Miseria", price: 25000 },
    { category: "Narrativa", title: "Enriquez Mariana- Bajar es lo peor", price: 25000 },
    { category: "Narrativa", title: "Enriquez Mariana- Las cosas que perdimos en el fuego", price: 25000 },
    { category: "Narrativa", title: "Enriquez Mariana- Los peligros de fumar en la cama", price: 20000 },
    { category: "Narrativa", title: "Enriquez Mariana- Nuestra parte de noche", price: 35000 },
    { category: "Narrativa", title: "Enriquez Mariana- Un lugar soleado para gente sombría", price: 25000 },
    { category: "Narrativa", title: "Erika Lust- La cancion de Nora", price: 30000 },
    { category: "Narrativa", title: "Ernaux Annie-Pura pasión", price: 20000 },
    { category: "Narrativa", title: "Falco Federico- Los llanos", price: 25000 },
    { category: "Narrativa", title: "Gallardo Sara- Enero", price: 20000 },
    { category: "Narrativa", title: "Guerriero Leila- La llamada", price: 30000 },
    { category: "Narrativa", title: "Guerriero Leila- Los suicidas del fin del mundo", price: 25000 },
    { category: "Narrativa", title: "Highsmith Patricia- Carol", price: 30000 },
    { category: "Narrativa", title: "Jong Erica- Miedo a volar", price: 30000 },
    { category: "Narrativa", title: "Jufresa Laia - Umami", price: 25000 },
    { category: "Narrativa", title: "July Miranda- El primer hombre malo", price: 25000 },
    { category: "Narrativa", title: "Kamiya Alejandra-La paciencia del agua sobre cada piedra", price: 20000 },
    { category: "Narrativa", title: "Kamiya Alejandra-Los árboles caídos también son el bosque", price: 20000 },
    { category: "Narrativa", title: "Kan Hang-La clase de griego", price: 25000 },
    { category: "Narrativa", title: "Kan Hang-La vegetariana", price: 25000 },
    { category: "Narrativa", title: "Kristóf Ágota-Claus y Lucas", price: 35000 },
    { category: "Narrativa", title: "Lemebel pedro- Adios mariquita linda", price: 25000 },
    { category: "Narrativa", title: "Lemebel pedro- Tengo miedo torero", price: 20000 },
    { category: "Narrativa", title: "Lispector Clarice - Cerca del corazón salvaje", price: 25000 },
    { category: "Narrativa", title: "Lispector Clarice - Cuentos I", price: 30000 },
    { category: "Narrativa", title: "Lispector Clarice - Cuentos II", price: 25000 },
    { category: "Narrativa", title: "Munro Alice - Las Lunas De Jupiter", price: 30000 },
    { category: "Narrativa", title: "Oesterheld Héctor G.-El Eternauta", price: 35000 },
    { category: "Narrativa", title: "Plath Sylvia-La campana de cristal", price: 30000 },
    { category: "Narrativa", title: "Porchia Antonio- Voces (10x14cm)", price: 20000 },
    { category: "Narrativa", title: "Rooney Sally - Gente Normal", price: 30000 },
    { category: "Narrativa", title: "Saki - Cuentos De Humor Y De Horror", price: 20000 },
    { category: "Narrativa", title: "Schweblin Samanta- Pájaros en la boca y otros cuentos", price: 25000 },
    { category: "Narrativa", title: "Schweblin Samanta- El buen mal", price: 25000 },
    { category: "Narrativa", title: "Shruti Swamy-Una casa es un cuerpo", price: 25000 },
    { category: "Narrativa", title: "Smith Patty - Éramos unos niños", price: 30000 },
    { category: "Narrativa", title: "Smith Patty - Tejiendo Sueños", price: 20000 },
    { category: "Narrativa", title: "Tibuleac Tatiana-El verano en que mi madre", price: 20000 },
    { category: "Narrativa", title: "Uhart Hebe - Relatos reunidos", price: 30000 },
    { category: "Narrativa", title: "Uhart Hebe - Un Dia Cualquiera", price: 20000 },
    { category: "Narrativa", title: "Venturini Aurora- El marido de mi madrastra", price: 25000 },
    { category: "Narrativa", title: "Venturini Aurora- Las amigas", price: 20000 },
    { category: "Narrativa", title: "Venturini Aurora- Las primas", price: 20000 },
    { category: "Narrativa", title: "Virginie Despentes- Fóllame", price: 25000 },
    { category: "Narrativa", title: "Wiener Gabriela- Atusparia", price: 25000 },
    { category: "Narrativa", title: "Zambra Alejandro- Poeta chileno", price: 30000 },
    { category: "Fantástica Ficción", title: "Bodoc Liliana - Los Dias de la sombra II", price: 30000 },
    { category: "Fantástica Ficción", title: "Bodoc Liliana - Los Dias del fuego III", price: 35000 },
    { category: "Fantástica Ficción", title: "Bodoc Liliana - Los Dias Del Venado I", price: 30000 },
    { category: "Fantástica Ficción", title: "SAGA DE LOS CONFINES completa", price: 72000 },
    { category: "Fantástica Ficción", title: "George R. R. Martin-Fuego y sangre", price: 35000 },
    { category: "Fantástica Ficción", title: "Huxley Aldous - Un Mundo Feliz", price: 25000 },
    { category: "Fantástica Ficción", title: "Olaf Stapledon-El hacedor de estrellas", price: 25000 },
    { category: "Fantástica Ficción", title: "Olaf Stapledon-JUAN RARO", price: 25000 },
    { category: "Fantástica Ficción", title: "Orwell George- 1984", price: 30000 },
    { category: "Autoconocimiento", title: "Arroyo Stephen - Manual De Interpretacion De La Carta Natal", price: 25000 },
    { category: "Autoconocimiento", title: "Castaneda Carlos - El arte de ensoñar", price: 30000 },
    { category: "Autoconocimiento", title: "Castaneda Carlos - El Don Del Aguila", price: 30000 },
    { category: "Autoconocimiento", title: "Castaneda Carlos - El fuego interno", price: 30000 },
    { category: "Autoconocimiento", title: "Castaneda Carlos - El lado activo del infinito", price: 25000 },
    { category: "Autoconocimiento", title: "Castaneda Carlos - Una Realidad Aparte", price: 30000 },
    { category: "Autoconocimiento", title: "Castaneda Carlos - Viaje A Ixtlan", price: 30000 },
    { category: "Autoconocimiento", title: "Castaneda Carlos -El conocimiento silencioso", price: 25000 },
    { category: "Autoconocimiento", title: "Castaneda Carlos -El segundo anillo de poder", price: 30000 },
    { category: "Autoconocimiento", title: "Castaneda Carlos- Las enseñanzas de don juan", price: 30000 },
    { category: "Autoconocimiento", title: "Castaneda Carlos- Relatos de poder", price: 30000 },
    { category: "Autoconocimiento", title: "Castaneda Carlos-La rueda del tiempo", price: 20000 },
    { category: "Autoconocimiento", title: "Clear James-Hábitos atómicos", price: 25000 },
    { category: "Autoconocimiento", title: "Florinda Donner- Shabono", price: 30000 },
    { category: "Autoconocimiento", title: "Jean-Luc Nancy-58 indicios sobre el cuerpo Extension", price: 20000 },
    { category: "Autoconocimiento", title: "Julia Cameron- El arte de escuchar", price: 25000 },
    { category: "Autoconocimiento", title: "Julia Cameron- El camino del artista", price: 25000 },
    { category: "Autoconocimiento", title: "Rolón Gabriel-La felicidad", price: 25000 },
    { category: "Autoconocimiento", title: "Ruiz Miguel-Los 4 acuerdos", price: 20000 },
    { category: "Autoconocimiento", title: "Sigman Mariano-La vida secreta de la mente", price: 25000 },
    { category: "Autoconocimiento", title: "Sigman Mariano-El poder de las palabras", price: 25000 },
    { category: "Autoconocimiento", title: "Tolle Eckhart -El poder del ahora", price: 25000 },
    { category: "Autoconocimiento", title: "Wolynn Mark- Este dolor no es mio", price: 25000 },
    { category: "Salud mental", title: "Barkley Russell A. - Tomar el control del TDAH en la adultez", price: 25000 },
    { category: "Salud mental", title: "Erro Javier - Saldremos De Esta", price: 20000 },
    { category: "Salud mental", title: "BALLUS CARLOS - Hablemos claro, como convivir con la", price: 25000 }
  ];

  const [cart, setCart] = useState([]);
  const [searchTerm, setSearchTerm] = useState("");
  const [isCartOpen, setIsCartOpen] = useState(false);
  const [orderConfirmed, setOrderConfirmed] = useState(false);

  const filteredProducts = useMemo(() => {
    return rawData.filter(product => 
      product.title.toLowerCase().includes(searchTerm.toLowerCase()) ||
      product.category.toLowerCase().includes(searchTerm.toLowerCase())
    );
  }, [searchTerm]);

  const groupedProducts = useMemo(() => {
    return filteredProducts.reduce((acc, product) => {
      if (!acc[product.category]) acc[product.category] = [];
      acc[product.category].push(product);
      return acc;
    }, {});
  }, [filteredProducts]);

  const addToCart = (product) => {
    setCart(prev => {
      const existing = prev.find(item => item.title === product.title);
      if (existing) {
        return prev.map(item => 
          item.title === product.title ? { ...item, quantity: item.quantity + 1 } : item
        );
      }
      return [...prev, { ...product, quantity: 1 }];
    });
  };

  const updateQuantity = (title, delta) => {
    setCart(prev => prev.map(item => {
      if (item.title === title) {
        const newQty = Math.max(0, item.quantity + delta);
        return { ...item, quantity: newQty };
      }
      return item;
    }).filter(item => item.quantity > 0));
  };

  const cartCount = cart.reduce((sum, item) => sum + item.quantity, 0);
  const subtotal = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
  
  // Promo Verano: 10% llevando 2 o más
  const discountAmount = cartCount >= 2 ? subtotal * 0.1 : 0;
  const total = subtotal - discountAmount;

  const formatCurrency = (val) => {
    return new Intl.NumberFormat('es-AR', { style: 'currency', currency: 'ARS', maximumFractionDigits: 0 }).format(val);
  };

  const handleCheckout = () => {
    const promoText = discountAmount > 0 ? `\n🎁 *Promo Verano:* -${formatCurrency(discountAmount)} (10% OFF)` : "";
    const message = `¡Hola Ediciones Orson! Me gustaría realizar un pedido:\n\n` +
      cart.map(item => `- ${item.title} x${item.quantity} (${formatCurrency(item.price * item.quantity)})`).join('\n') +
      `\n\n*Subtotal: ${formatCurrency(subtotal)}*` +
      promoText +
      `\n*Total final: ${formatCurrency(total)}*\n\n` +
      `Método de pago: Mercado Pago (edicionesorson)\n` +
      `Coordinaré la entrega/envío por aquí.`;
    
    window.open(`https://wa.me/5493585141623?text=${encodeURIComponent(message)}`, '_blank');
    setOrderConfirmed(true);
    setTimeout(() => {
      setOrderConfirmed(false);
      setCart([]);
      setIsCartOpen(false);
    }, 3000);
  };

  return (
    <div className="min-h-screen bg-slate-50 font-sans text-slate-900">
      {/* Banner de Promo Verano */}
      <div className="bg-orange-500 text-white overflow-hidden py-3 relative border-b border-orange-600 shadow-md">
        <div className="flex whitespace-nowrap animate-marquee items-center gap-12">
          {[...Array(6)].map((_, i) => (
            <div key={i} className="flex items-center gap-3 font-black uppercase text-sm italic tracking-widest shrink-0">
              <Sun className="animate-spin-slow text-yellow-200" size={20} />
              <span>Promo de verano: Llevando 2 libros o más 10% de descuento</span>
              <Tag className="text-yellow-200" size={20} />
            </div>
          ))}
        </div>
      </div>

      <header className="sticky top-0 z-30 bg-white/90 backdrop-blur-md border-b shadow-sm">
        <div className="max-w-5xl mx-auto px-4 h-16 flex items-center justify-between">
          <div className="flex items-center gap-2">
            <div className="bg-indigo-600 p-1.5 rounded-lg shadow-lg shadow-indigo-200">
              <BookOpen className="text-white" size={22} />
            </div>
            <h1 className="text-xl font-black tracking-tighter text-slate-800 uppercase italic">Ediciones Orson</h1>
          </div>
          <button onClick={() => setIsCartOpen(true)} className="relative p-2.5 bg-slate-100 hover:bg-slate-200 rounded-2xl transition-all active:scale-90 group">
            <ShoppingCart size={22} className="text-slate-700 group-hover:text-indigo-600" />
            {cartCount > 0 && (
              <span className="absolute -top-1 -right-1 bg-orange-600 text-white text-[10px] font-black w-5 h-5 flex items-center justify-center rounded-full border-2 border-white animate-bounce">
                {cartCount}
              </span>
            )}
          </button>
        </div>
      </header>

      <main className="max-w-5xl mx-auto px-4 py-8">
        <div className="mb-8 p-6 bg-gradient-to-br from-indigo-700 via-indigo-800 to-slate-900 rounded-3xl text-white shadow-xl shadow-indigo-100 relative overflow-hidden">
          <div className="relative z-10">
            <h2 className="text-3xl font-black mb-2 flex items-center gap-3 uppercase italic tracking-tighter">
              Catálogo 2026
            </h2>
            <p className="text-sm opacity-80 max-w-md leading-relaxed font-medium">
              Papel Ledesma Nat 75gr (B&N) y tapas full color laminadas. <br/>
              <span className="inline-flex items-center gap-1 mt-2 bg-indigo-500/30 px-3 py-1 rounded-full border border-white/10">📦 Demora de 5 a 10 días hábiles.</span>
            </p>
          </div>
          <BookOpen className="absolute -right-10 -bottom-10 text-white/5 w-64 h-64 rotate-12" />
        </div>

        <div className="relative mb-12 group">
          <Search className="absolute left-5 top-1/2 -translate-y-1/2 text-slate-400 group-focus-within:text-indigo-600 transition-colors" size={22} />
          <input 
            type="text" 
            placeholder="Buscar por título, autor o género..." 
            className="w-full pl-14 pr-6 py-5 bg-white border-2 border-slate-100 rounded-3xl focus:outline-none focus:border-indigo-500 shadow-sm transition-all text-lg placeholder:text-slate-300"
            value={searchTerm}
            onChange={(e) => setSearchTerm(e.target.value)}
          />
        </div>

        {Object.entries(groupedProducts).length > 0 ? (
          Object.entries(groupedProducts).map(([category, products]) => {
            const style = categoryStyles[category] || categoryStyles.default;
            return (
              <section key={category} className="mb-14">
                <div className="flex items-center gap-4 mb-8">
                  <h2 className={`text-2xl font-black uppercase tracking-tight italic ${style.text}`}>
                    {category}
                  </h2>
                  <div className={`h-[2px] flex-1 rounded-full opacity-30 ${style.button}`}></div>
                </div>
                
                <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                  {products.map((product, idx) => (
                    <div key={idx} className="bg-white rounded-[2rem] border border-slate-100 p-7 flex flex-col justify-between hover:shadow-2xl hover:-translate-y-1.5 transition-all duration-500 group relative overflow-hidden">
                      <div className="mb-6 relative z-10">
                        <span className={`inline-block px-3 py-1 rounded-xl text-[10px] font-black uppercase mb-4 border shadow-sm ${style.badge} ${style.text} ${style.bg}`}>
                          {category}
                        </span>
                        <h3 className="font-bold text-slate-800 leading-tight text-xl group-hover:text-indigo-600 transition-colors duration-300">{product.title}</h3>
                      </div>
                      
                      <div className="flex items-center justify-between mt-auto pt-6 border-t border-slate-50 relative z-10">
                        <div>
                          <p className={`text-2xl font-black tracking-tight ${style.accent}`}>
                            {formatCurrency(product.price)}
                          </p>
                          <p className="text-[10px] text-slate-400 font-bold uppercase tracking-widest mt-0.5">Precio unitario</p>
                        </div>
                        <button 
                          onClick={() => addToCart(product)}
                          className={`flex items-center gap-2 px-6 py-3.5 rounded-2xl text-white font-black text-sm shadow-xl transition-all active:scale-90 ${style.button}`}
                        >
                          <Plus size={18} strokeWidth={3} /> AGREGAR
                        </button>
                      </div>
                      <div className={`absolute top-0 right-0 w-24 h-24 -mr-12 -mt-12 rounded-full opacity-[0.03] transition-transform duration-700 group-hover:scale-150 ${style.button}`}></div>
                    </div>
                  ))}
                </div>
              </section>
            );
          })
        ) : (
          <div className="text-center py-32 bg-white rounded-[3rem] border-2 border-dashed border-slate-200 shadow-inner">
            <Search size={64} className="mx-auto text-slate-100 mb-6" />
            <p className="text-slate-400 font-bold text-xl uppercase tracking-tighter">Sin resultados para tu búsqueda</p>
            <button onClick={() => setSearchTerm("")} className="text-indigo-600 font-black mt-4 hover:underline uppercase text-sm tracking-widest">Mostrar todo el catálogo</button>
          </div>
        )}
      </main>

      {/* Modal Carrito */}
      {isCartOpen && (
        <div className="fixed inset-0 z-50 flex justify-end">
          <div className="absolute inset-0 bg-slate-900/60 backdrop-blur-md transition-opacity duration-300" onClick={() => setIsCartOpen(false)} />
          <div className="relative w-full max-w-md bg-white h-full shadow-2xl flex flex-col animate-in slide-in-from-right duration-500 ease-out rounded-l-[2.5rem]">
            <div className="p-8 border-b flex items-center justify-between bg-slate-50/50 rounded-tl-[2.5rem]">
              <div>
                <h2 className="text-3xl font-black text-slate-800 uppercase italic tracking-tighter">
                  TU PEDIDO
                </h2>
                <p className="text-[10px] text-indigo-600 font-black uppercase tracking-widest mt-1">
                  {cartCount} {cartCount === 1 ? 'ejemplar' : 'ejemplares'} seleccionados
                </p>
              </div>
              <button onClick={() => setIsCartOpen(false)} className="p-3 bg-white hover:shadow-xl rounded-2xl transition-all active:scale-90 border border-slate-100">
                <X size={24} strokeWidth={3} />
              </button>
            </div>

            <div className="flex-1 overflow-y-auto p-8 space-y-6">
              {cart.length === 0 ? (
                <div className="h-full flex flex-col items-center justify-center text-slate-200 gap-6">
                  <ShoppingCart size={100} strokeWidth={1} className="opacity-30" />
                  <p className="font-black text-xl uppercase tracking-tighter opacity-50">El carrito está vacío</p>
                </div>
              ) : (
                cart.map((item) => {
                  const style = categoryStyles[item.category] || categoryStyles.default;
                  return (
                    <div key={item.title} className={`flex flex-col p-6 rounded-[2rem] border-2 ${style.border} bg-white shadow-sm hover:shadow-md transition-all group`}>
                      <div className="flex justify-between gap-4 mb-5">
                        <h4 className="text-[15px] font-bold text-slate-800 leading-tight">{item.title}</h4>
                        <span className={`text-lg font-black whitespace-nowrap ${style.accent}`}>{formatCurrency(item.price)}</span>
                      </div>
                      <div className="flex items-center justify-between">
                        <span className={`text-[9px] font-black uppercase px-2.5 py-1 rounded-lg ${style.bg} ${style.text}`}>{item.category}</span>
                        <div className="flex items-center gap-4 bg-slate-100 rounded-2xl p-1.5 px-3 border border-slate-200">
                          <button onClick={() => updateQuantity(item.title, -1)} className="p-1 hover:text-red-600 transition-colors">
                            <Minus size={18} strokeWidth={3} />
                          </button>
                          <span className="font-black text-lg w-5 text-center">{item.quantity}</span>
                          <button onClick={() => updateQuantity(item.title, 1)} className="p-1 hover:text-green-600 transition-colors">
                            <Plus size={18} strokeWidth={3} />
                          </button>
                        </div>
                      </div>
                    </div>
                  );
                })
              )}
            </div>

            {cart.length > 0 && (
              <div className="p-8 bg-white border-t-2 border-slate-50 space-y-5 rounded-bl-[2.5rem]">
                <div className="space-y-3">
                  <div className="flex justify-between text-slate-400 font-bold text-[11px] uppercase tracking-wider">
                    <span>Subtotal del pedido</span>
                    <span>{formatCurrency(subtotal)}</span>
                  </div>
                  
                  {cartCount >= 2 ? (
                    <div className="flex justify-between text-orange-600 font-black text-xs uppercase bg-orange-50 p-3 rounded-2xl border border-orange-100 animate-pulse">
                      <div className="flex items-center gap-2 italic">
                        <Tag size={14} strokeWidth={3} /> Promo Verano (10% OFF)
                      </div>
                      <span>-{formatCurrency(discountAmount)}</span>
                    </div>
                  ) : (
                    <div className="text-[10px] text-slate-500 font-bold italic p-3 bg-indigo-50/50 rounded-2xl text-center border border-indigo-100/50">
                      🎁 ¡Agregá {2 - cartCount} libro más para el 10% OFF!
                    </div>
                  )}
                  
                  <div className="flex justify-between items-end pt-4 border-t border-slate-50">
                    <span className="text-slate-800 font-black text-sm uppercase">Total a pagar</span>
                    <span className="text-5xl font-black text-indigo-700 leading-none tracking-tighter">{formatCurrency(total)}</span>
                  </div>
                </div>
                
                <button 
                  onClick={handleCheckout}
                  className="w-full bg-green-600 hover:bg-green-700 text-white py-6 rounded-[1.5rem] font-black text-xl flex items-center justify-center gap-3 shadow-2xl shadow-green-200 transition-all active:scale-95 active:translate-y-1"
                >
                  <Send size={24} strokeWidth={3} /> COMPRAR POR WHATSAPP
                </button>
              </div>
            )}
          </div>
        </div>
      )}

      {orderConfirmed && (
        <div className="fixed bottom-12 left-1/2 -translate-x-1/2 z-[60] bg-slate-900 text-white px-10 py-5 rounded-[2rem] flex items-center gap-5 shadow-2xl animate-in fade-in zoom-in duration-300">
          <div className="bg-green-500 p-2 rounded-full shadow-lg shadow-green-500/50">
            <CheckCircle className="text-white" size={26} strokeWidth={3} />
          </div>
          <div>
            <p className="font-black text-sm uppercase italic tracking-widest">¡Excelente elección!</p>
            <p className="text-[10px] opacity-60 font-bold uppercase">Redirigiendo al chat...</p>
          </div>
        </div>
      )}

      <style>{`
        @keyframes marquee {
          0% { transform: translateX(0); }
          100% { transform: translateX(-50%); }
        }
        .animate-marquee {
          animation: marquee 40s linear infinite;
        }
        .animate-spin-slow {
          animation: spin 8s linear infinite;
        }
        @keyframes spin {
          from { transform: rotate(0deg); }
          to { transform: rotate(360deg); }
        }
      `}</style>
    </div>
  );
};

export default App;
