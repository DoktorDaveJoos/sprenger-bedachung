<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <Breadcrumb :items="items" title="E-Mobilitätsberatung" />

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
              <h1 class="project-details-title">Mit dem Strom!</h1>
              <p>
                Die Elektrifizierung des PKWs und die Umstellung auf autonomes
                Fahren sowie Carsharing Konzepte sind bereits in Deutschland
                angekommen. Seit April ist mit der Mercedes S-Klasse das erste
                Auto weltweit auf dem Markt, dass das autonome Fahren nach Level
                3 möglich macht. Zudem sollen die ersten elektrischen autonomen
                Taxen in München auf die Straßen kommen. Gerne berate ich Sie zu
                den heutigen Möglichkeiten, die sich durch die Einführung der
                elektrischen Fahrzeuge, für Sie auf Tun.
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
          text: "E-Mobilitätsberatung",
          active: true,
        },
      ],
    };
  },
};
</script>
