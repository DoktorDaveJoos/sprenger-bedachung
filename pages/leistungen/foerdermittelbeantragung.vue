<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <Breadcrumb :items="items" title="Fördermittelbeantragung" />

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
              <h1 class="project-details-title">Unterstützung.</h1>
              <p>
                Ich unterstütze Sie gerne bei der Beantragung der
                Fördergelder.<br />
                Gerne übernehme ich per Vollmacht auch den ganzen Prozess,
                dadurch haben Sie kein Risiko Fristen zu versäumen oder
                Einzelheiten zu vergessen und können sich voll und ganz auf das
                bevorstehende Projekt konzentrieren.
              </p>
            </div>
          </div>
          <!-- Blockqute area End -->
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
          text: "Fördermittelbeantragung",
          active: true,
        },
      ],
    };
  },
};
</script>
