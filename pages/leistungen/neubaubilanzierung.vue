<template>
  <div class="main-container">
    <TheHeaderTwo />

    <OffCanvasMobileMenu />

    <Breadcrumb :items="items" title="Neubaubilanzierung" />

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
              <h1 class="project-details-title">From scratch!</h1>
              <p>
                Durch das enormere Antragsaufkommen der letzten Monate hat die
                KFW die Neubauförderung am 24.01.2022 fürs Erste eingestellt.
                Zudem soll das System für Neubauten und deren Förderung
                überarbeitet werden. Was allerdings schon sicher ist, dass keine
                Neubauten, die über einem KFW40 Standard liegen, bezuschusst
                werden. 
                <br />
                <br />
                
                
                <strong>Nähere Informationen folgen, sobald das Programm wieder
                aufgenommen wird.</strong>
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
          text: "Neubaubilanzierung",
          active: true,
        },
      ],
    };
  },
};
</script>
