# Research

My research is in theoretical condensed matter physics, with a focus on interaction-driven phenomena in quantum materials. I am particularly interested in moiré systems, electron-phonon coupling, strongly correlated electronic phases, and non-Hermitian effects in quantum systems.


## Moiré materials and electron-phonon coupling

<div class="research-feature">
  <div class="research-slider" id="slider-moire">
    <div class="slides">
      <img src="../images/research/moire1.png" class="slide active" alt="Moiré 1">
      <img src="../images/research/moire2.png" class="slide" alt="Moiré 2">
      <img src="../images/research/moire3.png" class="slide" alt="Moiré 3">
      <img src="../images/research/moire4.png" class="slide" alt="Moiré 4">
    </div>

    <button class="slider-btn prev" onclick="changeSlide('slider-moire', -1)">❮</button>
    <button class="slider-btn next" onclick="changeSlide('slider-moire', 1)">❯</button>

    <div class="slider-dots">
      <span class="dot active" onclick="goToSlide('slider-moire', 0)"></span>
      <span class="dot" onclick="goToSlide('slider-moire', 1)"></span>
      <span class="dot" onclick="goToSlide('slider-moire', 2)"></span>
      <span class="dot" onclick="goToSlide('slider-moire', 3)"></span>
    </div>
  </div>

  <div class="research-feature-text">
    <p>
      A central part of my research concerns moiré materials and van der Waals heterostructures,
      especially twisted bilayer systems and transition metal dichalcogenide heterostructures.
      I study how lattice degrees of freedom couple to electronic states, and how electron-phonon
      interactions shape optical response, excitation processes, and correlated phases in
      low-dimensional materials.
    </p>
  </div>
</div>

## Strongly correlated phases and ordering phenomena

<div class="research-feature">
  <div class="research-slider" id="slider-correlated">
    <div class="slides">
      <img src="../images/research/correlated1.png" class="slide active" alt="Correlated 1">
      <img src="../images/research/correlated2.png" class="slide" alt="Correlated 2">
      <img src="../images/research/correlated3.png" class="slide" alt="Correlated 3">
    </div>

    <button class="slider-btn prev" onclick="changeSlide('slider-correlated', -1)">❮</button>
    <button class="slider-btn next" onclick="changeSlide('slider-correlated', 1)">❯</button>

    <div class="slider-dots">
      <span class="dot active" onclick="goToSlide('slider-correlated', 0)"></span>
      <span class="dot" onclick="goToSlide('slider-correlated', 1)"></span>
      <span class="dot" onclick="goToSlide('slider-correlated', 2)"></span>
    </div>
  </div>

  <div class="research-feature-text">
    <p>
      I also work on interaction-driven ordering in lattice models of correlated electrons.
      My recent work includes bond ordering in flux phases, loop current fluctuations,
      and related broken-symmetry states. More broadly, I am interested in how interactions
      generate competing ordered phases and how these phases can be characterized theoretically.
    </p>
  </div>
</div>

## Non-Hermitian quantum systems

Another direction of my research is non-Hermitian physics. In this context, I study how non-Hermitian structure modifies localization, dynamics, and quantum control in model systems, and how these effects can lead to qualitatively new physical behavior beyond conventional Hermitian settings.

## Selected calculations

Numerical examples from my research code. Each figure links to the full-size image.

<div class="research-project-figures">
  <figure>
    <a href="../images/research/phonon-temperature-spectra.png"><img src="../images/research/phonon-temperature-spectra.png" alt="Phonon-assisted absorption: Temperature dependence of exciton–phonon absorption spectra." width="951" height="951" loading="lazy"></a>
    <figcaption><strong>Phonon-assisted absorption</strong><br>Temperature dependence of exciton–phonon absorption spectra.<br><a href="https://github.com/lyfstefan/phonon-assisted-absorption">Code</a></figcaption>
  </figure>
  <figure>
    <a href="../images/research/bond-order-phase-regions.png"><img src="../images/research/bond-order-phase-regions.png" alt="Bond ordering in flux phases: Phase regions within two loop-current ansätze." width="1044" height="626" loading="lazy"></a>
    <figcaption><strong>Bond ordering in flux phases</strong><br>Phase regions within two loop-current ansätze.<br><a href="https://github.com/lyfstefan/bond-order-flux-phases">Code</a></figcaption>
  </figure>
  <figure>
    <a href="../images/research/bond-order-comparison.png"><img src="../images/research/bond-order-comparison.png" alt="Bond ordering in flux phases: Current strength, bond ordering, and square-plaquette flux." width="1064" height="1489" loading="lazy"></a>
    <figcaption><strong>Bond ordering in flux phases</strong><br>Current strength, bond ordering, and square-plaquette flux.<br><a href="https://github.com/lyfstefan/bond-order-flux-phases">Code</a></figcaption>
  </figure>
  <figure>
    <a href="../images/research/quantum-walk-localization.png"><img src="../images/research/quantum-walk-localization.png" alt="Non-Hermitian quantum walks: Localized eigenstates and normalized time evolution in the partially broken regime." width="1228" height="1228" loading="lazy"></a>
    <figcaption><strong>Non-Hermitian quantum walks</strong><br>Localized eigenstates and normalized time evolution in the partially broken regime.<br><a href="https://github.com/lyfstefan/nonhermitian-quantum-walks">Code</a></figcaption>
  </figure>
  <figure>
    <a href="../images/research/affleck-phase-diagram.png"><img src="../images/research/affleck-phase-diagram.png" alt="Affleck mean-field flux model: Phase regions in a separate model with four complex bond parameters." width="547" height="610" loading="lazy"></a>
    <figcaption><strong>Affleck mean-field flux model</strong><br>Phase regions in a separate model with four complex bond parameters.<br><a href="https://github.com/lyfstefan/1988_Affleck">Code</a></figcaption>
  </figure>
</div>

<style>
.research-project-figures {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1.5rem;
  margin: 1.5rem 0;
}
.research-project-figures figure {
  margin: 0;
  padding: 0.8rem;
  border: 1px solid #e1e5eb;
  border-radius: 8px;
}
.research-project-figures img {
  display: block;
  width: 100%;
  height: 20rem;
  object-fit: contain;
  background: #fff;
}
.research-project-figures figcaption {
  margin-top: 0.75rem;
  font-size: 0.8rem;
  line-height: 1.6;
}
@media (max-width: 800px) {
  .research-project-figures {
    grid-template-columns: 1fr;
  }
}
</style>
