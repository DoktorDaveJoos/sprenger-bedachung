<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <Breadcrumb :items="items" title="Nachweis EWärmeG" />

    <!-- Project Details Section -->
    <div class="section-padding-top">
      <div class="container">
        <div class="row">
          <div class="col-lg-8 offset-lg-2 col-md-12">
            <!-- Project Details Content Start -->
            <div
              class="project-details-content"
              data-aos="fade-up"
              data-aos-delay="300"
            >
              <h1 class="project-details-title">Nachweis.</h1>
              <p>
                Einen EWärmeG- Nachweis (Erneuerbare-Wärme-Gesetz) müssen Sie
                unaufgefordert und fristgerecht ab Inbetriebnahme der neuen
                Heizungsanlage bis spätestens innerhalb 18 Monaten erbringen.
                Hierfür muss der Nachweis erbracht werden das mindestens 15% der
                verwendeten Energie aus Erneuerbaren Energien stammt. Das
                Nachweisformular aus Deckblatt, sachkundigem Nachweis mit den
                Erfüllungsoptionen wird von mir vorbereitet, ausgefüllt und
                übergeben.
              </p>
            </div>
            <!-- Project Details Content End -->
          </div>
        </div>
      </div>
    </div>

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

  data() {
    return {
      items: [
        {
          text: "Startseite",
          to: "/",
        },
        {
          text: "Leistungen",
          to: "/leistungen",
        },
        {
          text: "Nachweis EWärmeG",
          active: true,
        },
      ],
    };
  },
};
</script>
