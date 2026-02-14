<template>
  <div class="min-h-screen bg-gray-100 m-0 p-0">
    <!-- Top Bar -->
    <div class="bg-orange-600 py-2 px-4 text-sm text-white border-b border-gray-200">
      <div class="max-w-7xl mx-auto flex justify-end items-center space-x-6">
        <a href="tel:+15633433372" class="flex items-center hover:text-blue-600 transition-colors">
          <svg class="w-4 h-4 mr-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
          </svg>
          +1 (563) 343-3372
        </a>
        <a href="mailto:support@wordwellwriters.com" class="flex items-center hover:text-blue-600 transition-colors">
          <svg class="w-4 h-4 mr-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8m-18 4v7a2 2 0 002 2h14a2 2 0 002-2v-7M3 8l7.89 5.26a2 2 0 002.22 0L21 8"></path>
          </svg>
          support@wordwellwriters.com
        </a>
      </div>
    </div>

    <!-- Main Navigation -->
    <header class="bg-white shadow-md sticky top-0 z-50">
      <div class="max-w-7xl mx-auto px-4">
        <div class="flex justify-between items-center py-4">
          <!-- Logo -->
          <div class="flex items-center">
            <div class="w-10 h-10 bg-blue-600 rounded-lg flex items-center justify-center mr-3">
              <span class="text-white font-bold text-xl">W</span>
            </div>
            <h1 class="text-2xl font-bold text-gray-800">WordWell Writers</h1>
          </div>

          <!-- Navigation Links -->
          <nav class="hidden md:flex items-center space-x-8">
            <a href="#" class="text-blue-800 hover:text-orange-700 font-medium transition-colors">Home</a>
            <a href="#" class="text-blue-800 hover:text-orange-700 font-medium transition-colors">Services</a>
            <a href="#" class="text-blue-800 hover:text-orange-700 font-medium transition-colors">How It Works</a>
            <a href="#" class="text-blue-800 hover:text-orange-700 font-medium transition-colors">About Us</a>
            <a href="#" class="text-blue-800 hover:text-orange-700 font-medium transition-colors">Contact</a>
            <button class="bg-blue-800 hover:bg-orange-600 text-white px-6 py-2 rounded-lg font-semibold transition-colors">
              Order Now!
            </button>
          </nav>

          <!-- Mobile Menu Button -->
          <button class="md:hidden text-gray-700 hover:text-blue-600">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
            </svg>
          </button>
        </div>
      </div>
    </header>

   <!-- Hero Section -->
<section class="relative bg-gradient-to-br from-[#3c5593] to-[#2f4a8a] text-white py-28 px-6 overflow-hidden">

  <!-- Large background circles -->
  <div class="absolute -top-40 -right-40 w-[500px] h-[500px] bg-white/5 rounded-full"></div>
  <div class="absolute -bottom-40 -left-40 w-[400px] h-[400px] bg-white/5 rounded-full"></div>

  <div class="max-w-7xl mx-auto relative z-10 grid md:grid-cols-2 gap-16 items-center">

    <!-- LEFT SIDE -->
    <div>

      <!-- Badge -->
      <span class="inline-flex items-center bg-orange-500/20 text-orange-400 
                   text-xs font-semibold px-4 py-1.5 rounded-full mb-6">
        ✦ Trusted by 10,000+ students worldwide
      </span>

      <!-- Heading -->
      <h1 class="text-5xl md:text-6xl font-semibold leading-tight">
        Place Your Order <br />
        in Just a Few <br />
        <span class="text-orange-500">Simple Steps</span>
      </h1>

    </div>

    <!-- RIGHT SIDE -->
    <div>
      <p class="text-lg text-blue-100 leading-relaxed mb-10 max-w-lg">
        Getting started with WordWell Writers is quick, easy, and secure.
        Our ordering process is designed to save you time while ensuring
        we deliver high-quality, customized work.
      </p>

      <div class="flex flex-wrap gap-4">

        <!-- Primary Button -->
        <button class="bg-orange-500 hover:bg-orange-600 
                       px-10 py-4 rounded-full font-semibold 
                       transition-all duration-300 
                       flex items-center gap-2">

          <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
            <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.149-.67.149-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.074-.297-.149-1.255-.462-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.297-.347.446-.521.151-.172.2-.296.3-.495.099-.198.05-.372-.025-.521-.075-.148-.669-1.611-.916-2.206-.242-.579-.487-.501-.669-.51l-.57-.01c-.198 0-.52.074-.792.372s-1.04 1.016-1.04 2.479 1.065 2.876 1.213 3.074c.149.198 2.095 3.2 5.076 4.487.709.306 1.263.489 1.694.626.712.226 1.36.194 1.872.118.571-.085 1.758-.719 2.006-1.413.248-.695.248-1.29.173-1.414-.074-.123-.272-.198-.57-.347"/>
          </svg>

          GET HELP OVER WHATSAPP
        </button>

      </div>
    </div>
  </div>

  <!-- Softer Bottom Curve -->
  <div class="absolute bottom-0 left-0 w-full overflow-hidden leading-none">
    <svg viewBox="0 0 1440 150" class="w-full h-24" preserveAspectRatio="none">
      <path fill="#f3f4f6"
        d="M0,80 C360,140 1080,0 1440,80 L1440,150 L0,150 Z">
      </path>
    </svg>
  </div>

</section>


    <!-- Main Content - Order Form and Steps -->
    <section class="py-16 px-4">
      <div class="max-w-7xl mx-auto">
        <div class="grid lg:grid-cols-2 gap-12">
          <!-- Order Form -->
          <div class="bg-white rounded-lg shadow-lg p-8">
            <span class="inline-block text-blue-800  tracking-[0.2em] text-bold font-semibold mb-6">
        Essay Writing & Assignment Help Experts
      </span>
            <h2 class="text-l font-bold text-gray-800 mb-6">Ace Your Assignments with Real Experts! Skilled writers are standing by
               to deliver plagiarism-free, tailored solutions.</h2>
            
            <form class="space-y-6">
              <!-- Service Type -->
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Service Type</label>
                <select v-model="orderForm.serviceType" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                  <option value="">Select a service</option>
                  <option value="essay">Essay Writing</option>
                  <option value="research">Research Paper</option>
                  <option value="thesis">Thesis Writing</option>
                  <option value="editing">Editing Service</option>
                  <option value="dissertation">Dissertation</option>
                </select>
              </div>

              <!-- Academic Level -->
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Academic Level</label>
                <select v-model="orderForm.academicLevel" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                  <option value="">Select academic level</option>
                  <option value="high-school">High School</option>
                  <option value="undergraduate">Undergraduate</option>
                  <option value="graduate">Graduate</option>
                  <option value="phd">PhD</option>
                </select>
              </div>

              <!-- Subject -->
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Subject</label>
                <input 
                  v-model="orderForm.subject" 
                  type="text" 
                  placeholder="Enter your subject"
                  class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
                >
              </div>

              <!-- Instructions -->
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Instructions</label>
                <textarea 
                  v-model="orderForm.instructions" 
                  rows="4" 
                  placeholder="Provide specific requirements and guidelines..."
                  class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
                ></textarea>
              </div>

              <!-- Number of Pages -->
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Number of Pages</label>
                <select v-model="orderForm.pages" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                  <option value="">Select number of pages</option>
                  <option value="1">1 page (275 words)</option>
                  <option value="2">2 pages (550 words)</option>
                  <option value="3">3 pages (825 words)</option>
                  <option value="4">4 pages (1100 words)</option>
                </select>
              </div>

              <!-- Pricing Table -->
              <div class="bg-gray-50 border border-gray-200 rounded-lg p-4">
                <h4 class="font-semibold text-gray-800 mb-3">Total Cost</h4>
                 <div class="mt-3 pt-3 border-t border-gray-300"></div>
                <div class="space-y-2">
                  <div class="flex justify-between items-center py-2 ">
                    <span class="text-sm text-gray-600">1 page (275 words)</span>
                    <span class="font-semibold text-gray-800">$12.99</span>
                  </div>
                 
                </div>
                <div class="mt-3 pt-3 border-t border-gray-300">
                  <div class="flex justify-between items-center">
                    <span class="text-sm text-gray-500">Price per page:</span>
                    <span class="text-sm font-medium text-gray-700">$12.99</span>
                  </div>
                </div>
              </div>

             
              <!-- File Upload -->
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Upload Files</label>
                <div class="border-2 border-dashed border-gray-300 rounded-lg p-6 text-center hover:border-blue-500 transition-colors">
                  <svg class="mx-auto h-12 w-12 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12"></path>
                  </svg>
                  <p class="mt-2 text-sm text-gray-600">Click to upload or drag and drop</p>
                  <p class="text-xs text-gray-500">PNG, JPG, PDF up to 10MB</p>
                </div>
              </div>

              <!-- Price Display -->
              <div class="bg-blue-50 border border-blue-200 rounded-lg p-4">
                <div class="flex justify-between items-center">
                  <span class="text-lg font-semibold text-gray-800">Total Price:</span>
                  <span class="text-2xl font-bold text-blue-600">${{ calculatedPrice.toFixed(2) }}</span>
                </div>
              </div>

              <!-- Submit Button -->
              <button 
                type="submit" 
                class="w-full bg-orange-500 hover:bg-orange-600 text-white font-bold py-3 px-6 rounded-lg transition-colors"
                @click.prevent="submitOrder"
              >
                Place Your Order
              </button>
            </form>
          </div>

          <!-- Steps Section -->
          <div>
            <span class="inline-block text-blue-700 uppercase tracking-[0.2em] text-xs font-semibold mb-6">
        Order Academic Writing Services
      </span>
            <h2 class="text-3xl font-bold text-orange-700 mb-8">Fast, Secure & Easy Ordering for Your Academic Success!</h2>
            <p class="text-gray-600 mb-8">Placing your order with WordWell Writers is simple, fast, and completely secure. Follow these easy steps to get your custom-written paper delivered on time:</p>
            
            <div class="space-y-6">
              <div class="flex items-start gap-4">
                <div class="flex-shrink-0 w-10 h-10 bg-blue-600 text-white rounded-full flex items-center justify-center font-bold">
                  1
                </div>
                <div>
                  <h3 class="font-semibold text-lg mb-1">Select Service Type</h3>
                  <p class="text-gray-600">Choose from a wide range of academic writing services, including essays, research papers, theses, and editing.</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="flex-shrink-0 w-10 h-10 bg-blue-600 text-white rounded-full flex items-center justify-center font-bold">
                  2
                </div>
                <div>
                  <h3 class="font-semibold text-lg mb-1">Academic Level & Subject</h3>
                  <p class="text-gray-600">Indicate your level (Undergraduate, Graduate, PhD) and subject area to ensure the most suitable writer is assigned.</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="flex-shrink-0 w-10 h-10 bg-blue-600 text-white rounded-full flex items-center justify-center font-bold">
                  3
                </div>
                <div>
                  <h3 class="font-semibold text-lg mb-1">Provide Instructions</h3>
                  <p class="text-gray-600">Add specific requirements and guidelines so your chosen academic writing service meets your exact needs.</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="flex-shrink-0 w-10 h-10 bg-blue-600 text-white rounded-full flex items-center justify-center font-bold">
                  4
                </div>
                <div>
                  <h3 class="font-semibold text-lg mb-1">Upload Files</h3>
                  <p class="text-gray-600">Attach study materials, rubrics, or references for accurate results.</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="flex-shrink-0 w-10 h-10 bg-blue-600 text-white rounded-full flex items-center justify-center font-bold">
                  5
                </div>
                <div>
                  <h3 class="font-semibold text-lg mb-1">Choose Deadline</h3>
                  <p class="text-gray-600">From urgent 24-hour delivery to extended deadlines, our academic writing services adapt to your schedule.</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="flex-shrink-0 w-10 h-10 bg-blue-600 text-white rounded-full flex items-center justify-center font-bold">
                  6
                </div>
                <div>
                  <h3 class="font-semibold text-lg mb-1">Secure Payment Gateway</h3>
                  <p class="text-gray-600">Enjoy safe and encrypted transactions when you order academic writing services with us.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose Us Section -->
<section class="bg-[#2f4a8a] text-white overflow-hidden">
  <div class="max-w-7xl mx-auto px-6 lg:px-20">

    <!-- Centered header block -->
    <div class="text-center py-16 lg:py-20 max-w-3xl mx-auto">
      <span class="inline-block text-orange-400 uppercase tracking-[0.2em] text-xs font-semibold mb-6">
        Why Choose Us
      </span>
      <h2 class="text-4xl lg:text-5xl xl:text-6xl font-bold leading-tight mb-6">
        Our Academic Writing Services Online
      </h2>
      <p class="text-gray-300 text-lg leading-relaxed">
        Choosing the right writing partner can make all the difference. 
        At WordWell Writers, our services are designed to give you reliability, quality, and total peace of mind.
      </p>
      <div class="flex justify-center mt-8">
        <div class="w-20 h-1 bg-orange-500 rounded-full"></div>
      </div>
    </div>

    <!-- Full-width cards grid -->
    <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6 lg:gap-8 pb-20 lg:pb-24">

<div class="group bg-white/10 backdrop-blur-sm rounded-2xl p-6 flex flex-col transition-all duration-300 hover:bg-white/15 hover:shadow-xl hover:-translate-y-1 border border-white/5">
  <div class="w-11 h-11 flex-shrink-0 flex items-center justify-center text-orange-400/70 rounded-xl bg-white/5 mb-4 transition-colors duration-300 group-hover:text-orange-500">
    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
    </svg>
  </div>
  <h3 class="font-semibold text-base mb-2">Expert Academic Writers</h3>
  <p class="text-gray-300 text-sm leading-relaxed">Trained, professional writers with advanced degrees in various fields.</p>
</div>

<div class="group bg-white/10 backdrop-blur-sm rounded-2xl p-6 flex flex-col transition-all duration-300 hover:bg-white/15 hover:shadow-xl hover:-translate-y-1 border border-white/5">
  <div class="w-11 h-11 flex-shrink-0 flex items-center justify-center text-orange-400/70 rounded-xl bg-white/5 mb-4 transition-colors duration-300 group-hover:text-orange-500">
    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
    </svg>
  </div>
  <h3 class="font-semibold text-base mb-2">100% Original & Plagiarism-Free</h3>
  <p class="text-gray-300 text-sm leading-relaxed">Every paper is written from scratch and checked with advanced tools.</p>
</div>

<div class="group bg-white/10 backdrop-blur-sm rounded-2xl p-6 flex flex-col transition-all duration-300 hover:bg-white/15 hover:shadow-xl hover:-translate-y-1 border border-white/5">
  <div class="w-11 h-11 flex-shrink-0 flex items-center justify-center text-orange-400/70 rounded-xl bg-white/5 mb-4 transition-colors duration-300 group-hover:text-orange-500">
    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
    </svg>
  </div>
  <h3 class="font-semibold text-base mb-2">On-Time Delivery — Always</h3>
  <p class="text-gray-300 text-sm leading-relaxed">Deadlines matter. We deliver fast without compromising quality.</p>
</div>

<div class="group bg-white/10 backdrop-blur-sm rounded-2xl p-6 flex flex-col transition-all duration-300 hover:bg-white/15 hover:shadow-xl hover:-translate-y-1 border border-white/5">
  <div class="w-11 h-11 flex-shrink-0 flex items-center justify-center text-orange-400/70 rounded-xl bg-white/5 mb-4 transition-colors duration-300 group-hover:text-orange-500">
    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
    </svg>
  </div>
  <h3 class="font-semibold text-base mb-2">Secure & Confidential</h3>
    <p class="text-gray-300 text-sm leading-relaxed">All information, files, and payments are encrypted and protected.</p>
  </div>

<div class="group bg-white/10 backdrop-blur-sm rounded-2xl p-6 flex flex-col transition-all duration-300 hover:bg-white/15 hover:shadow-xl hover:-translate-y-1 border border-white/5">
  <div class="w-11 h-11 flex-shrink-0 flex items-center justify-center text-orange-400/70 rounded-xl bg-white/5 mb-4 transition-colors duration-300 group-hover:text-orange-500">
    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
    </svg>
  </div>
  <h3 class="font-semibold text-base mb-2">Affordable & Transparent Pricing</h3>
  <p class="text-gray-300 text-sm leading-relaxed">Competitive rates with no hidden charges — student-friendly prices.</p>
</div>

<div class="group bg-white/10 backdrop-blur-sm rounded-2xl p-6 flex flex-col transition-all duration-300 hover:bg-white/15 hover:shadow-xl hover:-translate-y-1 border border-white/5">
  <div class="w-11 h-11 flex-shrink-0 flex items-center justify-center text-orange-400/70 rounded-xl bg-white/5 mb-4 transition-colors duration-300 group-hover:text-orange-500">
    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/>
    </svg>
  </div>
  <h3 class="font-semibold text-base mb-2">Free Revisions</h3>
  <p class="text-gray-300 text-sm leading-relaxed">Not fully satisfied? We provide free revisions until you're happy.</p>
</div>

<div class="group bg-white/10 backdrop-blur-sm rounded-2xl p-6 flex flex-col transition-all duration-300 hover:bg-white/15 hover:shadow-xl hover:-translate-y-1 border border-white/5">
  <div class="w-11 h-11 flex-shrink-0 flex items-center justify-center text-orange-400/70 rounded-xl bg-white/5 mb-4 transition-colors duration-300 group-hover:text-orange-500">
    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>
    </svg>
  </div>
  <h3 class="font-semibold text-base mb-2">All Levels & Subjects</h3>
  <p class="text-gray-300 text-sm leading-relaxed">From high school to PhD — we cover all subjects and levels.</p>
</div>

<div class="group bg-white/10 backdrop-blur-sm rounded-2xl p-6 flex flex-col transition-all duration-300 hover:bg-white/15 hover:shadow-xl hover:-translate-y-1 border border-white/5">
  <div class="w-11 h-11 flex-shrink-0 flex items-center justify-center text-orange-400/70 rounded-xl bg-white/5 mb-4 transition-colors duration-300 group-hover:text-orange-500">
    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11a7 7 0 01-7 7m0 0a7 7 0 01-7-7m7 7v4m0 0H8m4 0h4m-4-8a3 3 0 01-3-3V5a3 3 0 116 0v6a3 3 0 01-3 3z"/>
    </svg>
  </div>
  <h3 class="font-semibold text-base mb-2">24/7 Customer Support</h3>
  <p class="text-gray-300 text-sm leading-relaxed">Our support team is available around the clock to assist you.</p>
</div>

    </div>
  </div>
</section>

    <!-- Privacy Notice -->
    <section class="py-8 px-4 bg-blue-50">
      <div class="max-w-4xl mx-auto">
        <div class="bg-blue-100 border border-blue-200 rounded-lg p-6">
          <div class="flex items-start gap-3">
            <svg class="w-6 h-6 text-blue-600 flex-shrink-0 mt-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
            </svg>
            <div>
              <h3 class="font-semibold text-blue-900 mb-2">Privacy & Security</h3>
              <p class="text-blue-800">Your personal information is always kept private and secure. We do not share your details with anyone. Important: Please avoid adding any personal data in the text area of the order form. Only include details related to your academic task.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Insights & Blogs Section -->
    <section class="py-16 px-6 bg-gray-50">
      <div class="max-w-6xl mx-auto">
        <div class="text-center mb-12">
          <span class="inline-block text-orange-600 uppercase tracking-[0.2em] text-xs font-semibold mb-6">
            Insights & Blogs
          </span>
          <h2 class="text-4xl font-bold text-gray-900 mb-4">Your Go-To Resource for Academic Success</h2>
        </div>

        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
          <!-- Blog Card 1 -->
          <div class="bg-white rounded-lg shadow-md hover:shadow-lg transition-shadow duration-300">
            <div class="p-6">
              <h3 class="font-semibold text-lg mb-3 text-gray-900">Mastering Academic Writing: Essential Tips for Students</h3>
              <p class="text-gray-600 text-sm mb-4">Learn proven strategies to improve your academic writing skills and achieve better grades.</p>
              <a href="#" class="text-orange-600 hover:text-orange-700 font-medium text-sm inline-flex items-center">
                Read More
                <svg class="w-4 h-4 ml-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                </svg>
              </a>
            </div>
          </div>

          <!-- Blog Card 2 -->
          <div class="bg-white rounded-lg shadow-md hover:shadow-lg transition-shadow duration-300">
            <div class="p-6">
              <h3 class="font-semibold text-lg mb-3 text-gray-900">Research Paper Structure: A Complete Guide</h3>
              <p class="text-gray-600 text-sm mb-4">Understanding the proper structure and format for academic research papers.</p>
              <a href="#" class="text-orange-600 hover:text-orange-700 font-medium text-sm inline-flex items-center">
                Read More
                <svg class="w-4 h-4 ml-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                </svg>
              </a>
            </div>
          </div>

          <!-- Blog Card 3 -->
          <div class="bg-white rounded-lg shadow-md hover:shadow-lg transition-shadow duration-300">
            <div class="p-6">
              <h3 class="font-semibold text-lg mb-3 text-gray-900">Citation Styles: APA vs MLA vs Chicago</h3>
              <p class="text-gray-600 text-sm mb-4">A comprehensive comparison of major citation styles and when to use each one.</p>
              <a href="#" class="text-orange-600 hover:text-orange-700 font-medium text-sm inline-flex items-center">
                Read More
                <svg class="w-4 h-4 ml-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                </svg>
              </a>
            </div>
          </div>

          <!-- Blog Card 4 -->
          <div class="bg-white rounded-lg shadow-md hover:shadow-lg transition-shadow duration-300">
            <div class="p-6">
              <h3 class="font-semibold text-lg mb-3 text-gray-900">Time Management for Academic Success</h3>
              <p class="text-gray-600 text-sm mb-4">Effective strategies to balance coursework, research, and personal life.</p>
              <a href="#" class="text-orange-600 hover:text-orange-700 font-medium text-sm inline-flex items-center">
                Read More
                <svg class="w-4 h-4 ml-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                </svg>
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <Footer />

  </div>
</template>

<script>
import Footer from '../components/Footer.vue'

export default {
  name: 'Orders',
  components: {
    Footer
  },
  data() {
    return {
      orderForm: {
        serviceType: '',
        academicLevel: '',
        subject: '',
        instructions: '',
        pages: '',
        deadline: ''
      },
      orders: [
        {
          id: 1001,
          serviceType: 'Essay Writing',
          customer: 'John Smith',
          date: '2024-01-15',
          status: 'Completed',
          total: 299.99
        },
        {
          id: 1002,
          serviceType: 'Research Paper',
          customer: 'Sarah Johnson',
          date: '2024-01-14',
          status: 'Processing',
          total: 149.50
        },
        {
          id: 1003,
          serviceType: 'Thesis Writing',
          customer: 'Mike Davis',
          date: '2024-01-13',
          status: 'Pending',
          total: 89.99
        },
        {
          id: 1004,
          serviceType: 'Editing Service',
          customer: 'Emily Wilson',
          date: '2024-01-12',
          status: 'Completed',
          total: 449.00
        },
        {
          id: 1005,
          serviceType: 'Dissertation',
          customer: 'David Brown',
          date: '2024-01-11',
          status: 'Shipped',
          total: 199.99
        }
      ]
    }
  },
  computed: {
    calculatedPrice() {
      let basePrice = 0
      
      // Base price by service type
      const servicePrices = {
        'essay': 20,
        'research': 35,
        'thesis': 50,
        'editing': 15,
        'dissertation': 80
      }
      
      // Multiplier by academic level
      const levelMultipliers = {
        'high-school': 1,
        'undergraduate': 1.5,
        'graduate': 2,
        'phd': 3
      }
      
      // Urgency multiplier by deadline
      const urgencyMultipliers = {
        '24': 3,
        '48': 2.5,
        '72': 2,
        '120': 1.5,
        '168': 1
      }
      
      if (this.orderForm.serviceType && servicePrices[this.orderForm.serviceType]) {
        basePrice = servicePrices[this.orderForm.serviceType]
      }
      
      if (this.orderForm.academicLevel && levelMultipliers[this.orderForm.academicLevel]) {
        basePrice *= levelMultipliers[this.orderForm.academicLevel]
      }
      
      if (this.orderForm.deadline && urgencyMultipliers[this.orderForm.deadline]) {
        basePrice *= urgencyMultipliers[this.orderForm.deadline]
      }
      
      return basePrice || 0
    }
  },
  methods: {
    getStatusClass(status) {
      const statusClasses = {
        'Completed': 'bg-green-100 text-green-800',
        'Processing': 'bg-yellow-100 text-yellow-800',
        'Pending': 'bg-gray-100 text-gray-800',
        'Shipped': 'bg-blue-100 text-blue-800'
      }
      return statusClasses[status] || 'bg-gray-100 text-gray-800'
    },
    getInitials(name) {
      return name.split(' ').map(n => n[0]).join('').toUpperCase()
    },
    formatDate(date) {
      return new Date(date).toLocaleDateString('en-US', {
        year: 'numeric',
        month: 'short',
        day: 'numeric'
      })
    },
    submitOrder() {
      // Validate form
      if (!this.orderForm.serviceType || !this.orderForm.academicLevel || !this.orderForm.subject || !this.orderForm.deadline) {
        alert('Please fill in all required fields')
        return
      }
      
      // Create new order
      const newOrder = {
        id: Math.max(...this.orders.map(o => o.id)) + 1,
        serviceType: this.getServiceTypeName(this.orderForm.serviceType),
        customer: 'Current User',
        date: new Date().toISOString().split('T')[0],
        status: 'Pending',
        total: this.calculatedPrice
      }
      
      this.orders.unshift(newOrder)
      
      // Reset form
      this.orderForm = {
        serviceType: '',
        academicLevel: '',
        subject: '',
        instructions: '',
        deadline: ''
      }
      
      alert('Order placed successfully!')
    },
    getServiceTypeName(serviceType) {
      const serviceNames = {
        'essay': 'Essay Writing',
        'research': 'Research Paper',
        'thesis': 'Thesis Writing',
        'editing': 'Editing Service',
        'dissertation': 'Dissertation'
      }
      return serviceNames[serviceType] || serviceType
    }
  }
}
</script>
