<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <Breadcrumb :items="items" title="Lüftungskonzept" />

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
              <h1 class="project-details-title">Frische Brise.</h1>
              <p>
                Ein Mindestluftvolumenstrom zum Feuchteschutz ist immer egal
                welches Gebäude sicher zu stellen. Hierfür wird die
                Luftwechselrate für ihr Gebäude berechnet und mit dem richtigen
                Konzept geprüft. Für ein KFW 40+ ist eine Lüftungsanlage
                verpflichtend und daher euch ein Lüftungskonzept notwendig.
                Zudem sollte man über ein Lüftungskonzept für Mietshäuser
                nachdenken, da hier die Verantwortung der richtigen Lüftung des
                Gebäudes, in der Hand des Mieters liegt.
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
          text: "Lüftungskonzept",
          active: true,
        },
      ],
    };
  },
};
</script>
