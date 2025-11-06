<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <Breadcrumb :items="items" title="Energieberatung" />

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
              <h1 class="project-details-title">Seite an Seite!</h1>
              <p>
                Wer sich im Dschungel der Förderungsgesetze und Richtlinien zu
                sämtlichen Themen interessiert oder Informationen benötigt kann
                sich gerne bei mir für eine unverbindlich Beratung melden. Zudem
                kann bei einer Bestandsaufnahme (Heizung, Fenster, Türen, Dach,
                Außenwänden ...) ziemlich schnell abgeleitet werden in welchem
                energetischen Zustand sich ihr Objekt befindet. Somit können
                umgehend Maßnahmen ergriffen werden wie zum Beispiel bei einer
                defekten Heizanlage die Förderungen und Richtlinien richtig zu
                erfüllen und zu nutzen. <br /> Über eine erfolgreiche Zusammenarbeit
                würde ich mich sehr freuen!
              </p>

              

             

             
            </div>
            <!-- Project Details Content End -->
          </div>
        </div>

        <!-- Blockqute area End -->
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
          text: "Energieberatung",
          active: true,
        },
      ],
    };
  },
};
</script>
