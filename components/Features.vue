<template>
  <div class="section-padding-top section-padding-bottom bg-light">
    <div class="container">
      <div class="row">
        <div class="col-12">
          <!-- Section Title Start -->
          <div class="section-title" data-aos="fade-up" data-aos-delay="300">
            <h2 class="title">Was ich für Sie tun kann</h2>
          </div>
          <!-- Section Title End -->
        </div>

        <div class="col-12">
          <div class="service-inner-container">
            <div
              class="service-block"
              data-aos="fade-up"
              data-aos-delay="300"
              v-for="(service, index) in services"
              :key="index"
            >
              <div class="inner-box">
                <h5 class="title">
                  <n-link to="/about">{{ service.title }}</n-link>
                </h5>
                <p>{{ service.desc }}</p>
                <ul>
                  <li v-for="point in service.bulletpoints" v-bind:key="point">
                    {{ point }}
                  </li>
                </ul>
                <div class="inner-box-bottom">
                  <n-link to="/leistungen" class="more">Mehr Information</n-link>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      services: [
        {
          title: "Energieausweise",
          desc: "Expertise",
          bulletpoints: [
            "Zertifizierter Energieberater",
            "Anerkannt von der KfW",
            "Förderungsberatung",
            "Schnelle Durchführung",
            "Flexible Zeiten",
          ],
        },
        {
          title: "Energieberatung",
          desc: "Potentiale",
          bulletpoints: [
            "Fördermittelbeantragung",
            "Energieeinsparnachweise",
            "Baubegleitung",
            "Wärmebrückenberechnung",
            "Direkter Ansprechpartner",
          ],
        },
        {
          title: "Kfw",
          desc: "Förderungen und Zuschüsse",
          bulletpoints: [
            "KFW Effizienzhäuser Neubau",
            "KFW Sanierung zum Effizienzhaus",
            "KfW Sachverständigengutachten",
          ],
        },
        {
          title: "Und vieles mehr",
          desc: "Weitere Leistungen",
          bulletpoints: [
            "Individueller Sanierungsfahrplan",
            "Neubaubilanzierung",
            "Erneuerbare Energien",
            "E-Mobilitätsberatung",
            "Nachweis EWärmeG",
          ],
        },
      ],
    };
  },
};
</script>
