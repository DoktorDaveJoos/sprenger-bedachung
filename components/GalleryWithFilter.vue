<template>
  <div class="project-masonry-section">
    <div class="container">
      <div class="row">
        <div class="sorting-button">
          <button data-filter="all" class="port-filter">Alle</button>
          <button data-filter=".beratung" class="port-filter">Beratung</button>
          <button data-filter=".bafa" class="port-filter">BAFA</button>
          <button data-filter=".kfw" class="port-filter">KFW</button>
        </div>
      </div>

      <div
        class="row row-cols-lg-3 row-cols-md-2 row-cols-1 box mesonry-list mtn-30"
      >
        <!-- Single project Start -->
        <div
          class="col mix mt-30 group self-center"
          :class="project.category"
          v-for="(project, index) in projects"
          :key="index"
        >
          <div class="single-project-wrap">
            <div class="project-thumb position-relative flex justify-center">
              <nuxt-link :to="`/leistungen${project.url}`" class="image">
                <div
                  style="width: 330px; height: 400px"
                  class="flex justify-center items-center bg-gray-50 group-hover:bg-emerald-400 transition-colors ease-in-out duration-500"
                >
                  <img
                    style="width: 100px"
                    :src="project.imgSrc"
                    :alt="project.title"
                  />
                </div>
              </nuxt-link>
            </div>
            <div class="inner-content flex justify-center">
              <div style="width: 330px" class="flex flex-col">
                <div class="sub-title group-hover:text-emerald-400">
                  {{ project.category }}
                </div>
                <h4
                  class="title group-hover:text-emerald-400 hover:text-emerald-400"
                >
                  <n-link :to="`/leistungen/${project.url}`">{{
                    project.title
                  }}</n-link>
                </h4>
              </div>
            </div>
          </div>
        </div>
        <!-- Single project End -->
      </div>
      <div class="h-24"></div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      mixer: null,
      projects: [
        // BAFA
        {
          imgSrc: "/images/tile-logos/mein-sanierungsfahrplan.png",
          title: "Mein Sanierungsfahrplan",
          category: "bafa",
          url: "/sanierungsfahrplan",
        },
        {
          imgSrc: "/images/tile-logos/foerdermittelbeantragung.png",
          title: "Fördermittelbeantragung",
          category: "bafa",
          url: "/foerdermittelbeantragung",
        },
        {
          imgSrc: "/images/tile-logos/einzelmaßnahmen.png",
          title: "Einzelmaßnahmen",
          category: "bafa",
          url: "/einzelmaßnahmen",
        },
        // Beratung
        {
          imgSrc: "/images/tile-logos/energieberatung.png",
          title: "Energieberatung",
          category: "beratung",
          url: "/energieberatung",
        },
        {
          imgSrc: "/images/tile-logos/energieausweis.png",
          title: "Energieausweis",
          category: "beratung",
          url: "/energieausweis",
        },
        {
          imgSrc: "/images/tile-logos/nachweis-ewaermeg.png",
          title: "Nachweis EWärmeG",
          category: "beratung",
          url: "/nachweis-ewaermeg",
        },
        {
          imgSrc: "/images/tile-logos/e-mobilitaetsberatung.png",
          title: "E-Mobilitätsberatung",
          category: "beratung",
          url: "/e-mobilitaetsberatung",
        },
        {
          imgSrc: "/images/tile-logos/baubegleitung.png",
          title: "Baubegleitung",
          category: "beratung",
          url: "/baubegleitung",
        },
        {
          imgSrc: "/images/tile-logos/energieausweis.png",
          title: "QNG",
          category: "beratung",
          url: "/qng",
        },
        // KFW
        {
          imgSrc: "/images/tile-logos/sanierung-effizienzhaus-kfw.png",
          title: "Sanierung Effizienzhaus KFW",
          category: "kfw",
          url: "/sanierung-effizienzhaus-kfw",
        },
        {
          imgSrc: "/images/tile-logos/waermebrueckenberechnung.png",
          title: "Wärmebrückenberechnung",
          category: "kfw",
          url: "/waermebrueckenberechnung",
        },
        {
          imgSrc: "/images/tile-logos/neubaubilanzierung.png",
          title: "Neubaubilanzierung",
          category: "kfw",
          url: "/neubaubilanzierung",
        },
        {
          imgSrc: "/images/tile-logos/lueftungskonzept.png",
          title: "Lüftungskonzept",
          category: "kfw",
          url: "/lueftungskonzept",
        },
      ],
    };
  },

  mounted() {
    this.$nextTick(() => {
      const containerEl = document.querySelector(".box");
      this.mixer = new this.mixitup(containerEl);
    });
  },
};
</script>
