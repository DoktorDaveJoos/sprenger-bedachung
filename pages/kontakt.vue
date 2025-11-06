<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <!-- Contact Map Start -->
    <div class="section">
      <!--Google Map Area Start-->
      <div class="google-map-area w-100">
        <iframe
          class="contact-map"
          src="https://maps.google.com/maps?q=Atzenweiler%2032,%2088287%20Gruenkraut&t=&z=13&ie=UTF8&iwloc=&output=embed"
        ></iframe>
      </div>
      <!--Google Map Area Start-->
    </div>
    <!-- Contact Map End -->

    <!-- Contact Page Section Start -->
    <div class="contact-content-wrapper">
      <div class="container">
        <!-- Contact Info Boxed Start -->
        <div
          class="contact-info-boxed bg-light"
          data-aos="fade-up"
          data-aos-delay="300"
        >
          <div class="row">
            <div class="col-lg-6 col-md-6 col-12">
              <div class="inner-content">
                <h1 class="title">Grünkraut, <span>Ravensburg</span></h1>
                <span class="text"
                  >Atzenweiler 32<br />
                  88287 Grünkraut</span
                >
                <span class="email"
                  >Email:
                  <a href="mailto:hannes.jungert@energieberatung-rv.de"
                    >hannes.jungert@energieberatung-rv.de</a
                  ></span
                >
              </div>
            </div>
            <div class="col-lg-6 col-md-6 col-12">
              <div class="inner-info">
                <div class="mt-6">
                  <span class="call"
                    >Mobil:<br /><a href="tel:015223021307"
                      class="text-xs">0152/23021307</a
                    ></span
                  >
                </div>
                <div class="mt-6">
                  <span class="call"
                    >Festnetz:<br /><a href="tel:075118529289"
                      class="text-xs">0751/18529289</a
                    ></span
                  >
                </div>
              </div>
            </div>
          </div>
        </div>
        <!-- Contact Info Boxed End -->

        <!-- Form Boxed Start -->
        <div
          class="form-boxed bg-light mt-50"
          data-aos="fade-up"
          data-aos-delay="300"
        >
          <div class="section-title text-center">
            <h2 class="title">Schreib uns!</h2>
          </div>

          <div class="boxed-inner">
            <!-- Contact Form -->
            <div class="contact-form">
              <form>
                <div class="row">
                  <div class="col-lg-4 col-md-6 form-group">
                    <input
                      class="input-item"
                      type="text"
                      name="name"
                      placeholder="Name..."
                    />
                  </div>

                  <div class="col-lg-4 col-md-6 form-group">
                    <input
                      class="input-item"
                      type="email"
                      name="email"
                      placeholder="Deine Email"
                    />
                  </div>

                  <div class="col-lg-4 col-md-12 form-group">
                    <input
                      class="input-item"
                      type="text"
                      name="subject"
                      placeholder="Betreff"
                    />
                  </div>

                  <div class="col-lg-12 form-group mb-10">
                    <div class="input-item">
                      <textarea
                        class="textarea-item"
                        name="message"
                        placeholder="Nachricht"
                      ></textarea>
                    </div>
                  </div>

                  <div class="col-lg-12 text-center form-group">
                    <button
                      class="btn btn-primary btn-hover-dark"
                      type="submit"
                      name="submit"
                      id="submit"
                    >
                      <span class="txt">Nachricht schicken</span>
                    </button>
                  </div>
                  <p class="col-8 form-message mb-0"></p>
                </div>
              </form>
            </div>
            <!--End Contact Form -->
          </div>
        </div>
        <!-- Form Boxed End -->
      </div>
    </div>
    <!-- Contact Page Section End -->

    <Footer />

    <client-only>
      <back-to-top class="scroll-top" bottom="30px">
        <i class="arrow-top icofont-rounded-up"></i>
        <i class="arrow-bottom icofont-rounded-up"></i>
      </back-to-top>
    </client-only>
  </div>
</template>

<script>
export default {
  components: {
    TheHeaderTwo: () => import("@/components/TheHeaderTwo"),
    OffCanvasMobileMenu: () => import("@/components/OffCanvasMobileMenu"),
    Footer: () => import("@/components/Footer"),
  },

  head() {
    return {
      title: "Kontakt",
    };
  },
};
</script>
