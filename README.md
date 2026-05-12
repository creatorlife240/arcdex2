import React, { useState } from 'react';

export default function ArcDexSwap() {
  const [amount, setAmount] = useState('');

  return (
    <div className="min-h-screen bg-slate-900 text-white flex flex-col items-center justify-center p-4">
      {/* Header */}
      <nav className="w-full max-w-4xl flex justify-between items-center mb-12">
        <h1 className="text-2xl font-bold tracking-tighter text-cyan-400">ARC DEX <span className="text-xs bg-cyan-900 px-2 py-1 rounded text-cyan-100 ml-2">v2 TEST</span></h1>
        <button className="bg-cyan-500 hover:bg-cyan-400 text-slate-900 px-6 py-2 rounded-full font-bold transition-all">
          Connect Wallet
        </button>
      </nav>

      {/* Swap Box */}
      <main className="w-full max-w-md bg-slate-800 border border-slate-700 rounded-3xl p-6 shadow-2xl">
        <div className="flex justify-between mb-4">
          <span className="font-medium">Swap</span>
          <span className="text-slate-400 text-sm italic">Slippage: 0.5%</span>
        </div>

        {/* Input Field */}
        <div className="bg-slate-900 p-4 rounded-2xl mb-2 border border-transparent focus-within:border-cyan-500 transition-all">
          <div className="flex justify-between mb-2">
            <input 
              type="number" 
              placeholder="0.0" 
              className="bg-transparent text-2xl outline-none w-full font-semibold"
              value={amount}
              onChange={(e) => setAmount(e.target.value)}
            />
            <button className="bg-slate-700 px-3 py-1 rounded-xl text-sm font-bold">ETH</button>
          </div>
          <div className="text-xs text-slate-500">Balance: 0.00</div>
        </div>

        {/* Swap Arrow */}
        <div className="flex justify-center -my-3 relative z-10">
          <div className="bg-slate-800 border-4# arcdex2
