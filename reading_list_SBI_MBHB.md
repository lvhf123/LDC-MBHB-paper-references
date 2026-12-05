# Reading list: SBI for LISA MBHBs (LDC1-1 Radler paper)

Prepared for writing our paper *Truncated sequential flow-matching posterior estimation for massive black hole binaries in LISA Data Challenge* (Radler LDC1-1 MBHB, Falcon, round-based truncated sequential flow-matching posterior estimation; see Section 0).

The list comes from the INSPIRE-HEP citation graph around 20 seed papers (all papers citing them and all papers they cite), plus INSPIRE full-text searches for "Radler", "LDC-1A", "Sangria" and "Spritz" and keyword searches on arXiv. Each entry was checked against its abstract or full text. Coverage up to 2026-11-26.

The **In draft** column shows whether the arXiv ID already appears in `paper/main.bib` (refreshed 2026-12-02). BibTeX for every ✗ entry is in [`bib/additional_refs_SBI_MBHB.bib`](bib/additional_refs_SBI_MBHB.bib) (INSPIRE keys).

## 0. Our method, for positioning against the literature

Our pipeline is a **round-based truncated sequential SBI** method. What makes it different is how the sampling region moves from round to round: it is flexible and can both shrink and grow. The description below follows `falcon.estimators.FlowMatching` and `config_O1b.yml`.

- **Rounds.** Each round trains on a fixed snapshot of the simulation buffer (80% training, 20% validation) until early stopping.
  - Two flows are trained by flow matching in the standard-normal latent space of the prior: a conditional flow q_c(u|x) and a marginal flow q_m(u).
  - The round's network then has to beat the best network so far on the same validation data. If it does, the round is accepted; if not, it is rejected and the best network is kept.
  - Training stops after 10 rejected rounds in a row. The number of rounds is therefore not fixed in advance; the O1b reference run took 84 rounds and 3.3e5 simulations.
- **Proposal.** The proposal is the prior truncated to an outer region O.
  - Regions are level sets of q_c at the observation. Each region is frozen when it is created.
  - Once per round a two-region ladder (inner region I inside O, plus a stack of wider regions) checks how much of q_c's mass lies outside I. If it is more than the 3σ tail mass, the ladder **expands**, going back to a wider region. Otherwise it mints a candidate region at the 4σ tail mass, and **contracts** only if the candidate has at most 80% of I's prior volume. In all other cases it **holds**.
  - O is sampled by drawing from its own marginal flow and resampling by importance weights, gated on effective sample size.
- **Data.**
  - The run starts with 8000 simulations from the prior.
  - Each round adds 4000 simulations from the newly published region (`wait_for_sims`). In O1b, simulation pauses while a round trains.
  - After each accepted round, samples outside O are discarded, but the buffer never drops below 8000 samples. The buffer is capped at 64000.
- **Posterior.** Posterior samples are q_c draws cut at its 3σ contour. Because the training data are drawn from the truncated prior, **no importance weights or proposal correction** are needed, as in TSNPE ([arXiv:2210.04815](https://arxiv.org/abs/2210.04815)) and TMNRE ([arXiv:2107.01214](https://arxiv.org/abs/2107.01214)).

How this differs from the closest work:

| Method | How rounds and proposals work | How ours differs |
|---|---|---|
| TSNPE, Deistler et al. 2022 ([arXiv:2210.04815](https://arxiv.org/abs/2210.04815) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/2210.04815_Deistler2022_Truncated_proposals_for_scalable_and_hassle_free_simulation_based_infe.pdf)) | Fixed number of rounds and simulations per round. Each round truncates the prior to the HPR of the latest posterior, sampled by rejection sampling or SIR from the posterior. | Region moves with hysteresis (it can expand back), regions are frozen and nested, sampling uses the marginal flow, the buffer is pruned, and rounds pass an acceptance test. |
| TMNRE, Miller et al. 2021 ([arXiv:2107.01214](https://arxiv.org/abs/2107.01214) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/2107.01214_Miller2021_Truncated_Marginal_Neural_Ratio_Estimation.pdf)); Peregrine, Bhardwaj et al. 2023 ([arXiv:2304.02035](https://arxiv.org/abs/2304.02035) · [PDF](reference/SBI_and_statistical_methods/SBI_for_GW_ground_based/2304.02035_Bhardwaj2023_Peregrine_Sequential_simulation_based_inference_for_gravitational_wave.pdf)) | Ratio estimation with box-shaped marginal truncation that only shrinks. | Joint level-set regions of a posterior flow, which can also expand. |
| SNL for MBHBs, Martín Vílchez & Sopuerta 2024 ([arXiv:2406.00565](https://arxiv.org/abs/2406.00565) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2406.00565_V%C3%ADlchez2024_Efficient_Massive_Black_Hole_Binary_parameter_estimation_for_LISA_usin.pdf)) | 100 preset rounds of 10000 simulations each. The proposal is MCMC on the learned likelihood. | Learns the posterior directly; truncated-prior proposal; data-driven stopping. |
| SNPE-C / APT, Greenberg et al. 2019 ([arXiv:1905.07488](https://arxiv.org/abs/1905.07488) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/1905.07488_Greenberg2019_Automatic_Posterior_Transformation_for_Likelihood_Free_Inference.pdf)) | Proposal is the previous posterior, so a loss correction is required. | No correction, because the proposal is a truncated prior. |

> **Wording note.** Do not call our method "round-free". It trains in rounds; only the region schedule and the number of rounds are adaptive. 

## 1. Top papers to read first

| # | Paper | What it does | Why it matters for our paper | In draft |
|---|---|---|---|---|
| 1 | **Spadaro et al. (2026)** — *Accurate and efficient simulation-based inference for massive black-hole binaries with LISA* <br>[arXiv:2603.20431](https://arxiv.org/abs/2603.20431) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2603.20431_Spadaro2026_Accurate_and_efficient_simulation_based_inference_for_massive_black_ho.pdf) | Closest competitor. Amortized NPE (DINGO) for high-mass MBHBs with higher modes; 20k posterior samples in under a minute. | Main comparison for accuracy and cost: amortized NPE against our round-based truncated sequential approach for a single observation. | ✓ |
| 2 | **Martín Vílchez & Sopuerta (2024)** — *Efficient Massive Black Hole Binary parameter estimation for LISA using Sequential Neural Likelihood* <br>[arXiv:2406.00565](https://arxiv.org/abs/2406.00565) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2406.00565_V%C3%ADlchez2024_Efficient_Massive_Black_Hole_Binary_parameter_estimation_for_LISA_usin.pdf) | Sequential Neural Likelihood (multi-round SBI) for MBHBs in synthetic LISA data; the source parameters are taken from Spritz MBHB-1, the setup is close to Radler. | The direct sequential-SBI baseline for MBHBs. It is multi-round like ours, but it uses a preset schedule (100 rounds of 10k simulations) and MCMC on a learned likelihood. We instead learn the posterior and use a truncated-prior proposal that adapts its region, with validation-based round acceptance and stopping. Read it together with its companion paper [arXiv:2509.13842](https://arxiv.org/abs/2509.13842). | ✓ |
| 3 | **Srinivasan et al. (2026)** — *Low-Latency Alerts of Massive Black Hole Binaries in LISA* <br>[arXiv:2611.26411](https://arxiv.org/abs/2611.26411) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2611.26411_Srinivasan2026_Low_Latency_Alerts_of_Massive_Black_Hole_Binaries_in_LISA.pdf) | TRUFFLE: SBI for MBHB low-latency alerts. Transformer-summarized time/frequency data condition a normalizing flow; likelihood-based importance sampling corrects the result. | Very recent and very close in architecture (learned summaries of long TDI data plus a flow, then reweighting). Compare it with our tokenisation and embedding. | ✓ |
| 4 | **Mao et al. (2025)** — *Wavelet-domain flow-matching posterior estimation for LISA signals with data gaps* <br>[arXiv:2512.18290](https://arxiv.org/abs/2512.18290) · [PDF](reference/SBI_and_statistical_methods/SBI_for_other_LISA_sources/2512.18290_Mao2025_Wavelet_domain_flow_matching_posterior_estimation_for_LISA_signals_wit.pdf) | Flow-matching posterior estimation for LISA signals with data gaps; WDM wavelet coefficients compressed by a conv-Transformer; validated against PTMCMC. | The closest in method: flow matching plus learned compression of long LISA data. It also shows how gaps could be handled in our outlook. | ✓ |
| 5 | **Liang et al. (2024)** — *Rapid Parameter Estimation for Merging Massive Black Hole Binaries Using Continuous Normalizing Flows* <br>[arXiv:2407.07125](https://arxiv.org/abs/2407.07125) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2407.07125_Liang2024_Rapid_Parameter_Estimation_for_Merging_Massive_Black_Hole_Binaries_Usi.pdf) | Continuous normalizing flows (flow-matching style) for MBHB parameter estimation; posteriors comparable to nested sampling. | A prior flow-based MBHB result to position our flow-matching estimator against; compare its validation strategy with our nested-sampling checks. | ✓ |
| 6 | **Katz (2021)** — *A fully-automated end-to-end pipeline for massive black hole binary signal extraction from LISA data* <br>[arXiv:2111.01064](https://arxiv.org/abs/2111.01064) · [PDF](reference/paper_about_MBHB/01_LDC_MLDC_challenges_and_search_pipelines/2111.01064_Katz2021_A_fully_automated_end_to_end_pipeline_for_massive_black_hole_binary_si.pdf) | A fully automated likelihood-based pipeline (search plus heterodyned PE) tested on the Radler LDC-1A MBHB. | The likelihood-based reference on exactly our dataset; use it for the posterior comparison and cost discussion. | ✓ |
| 7 | **Cornish & Shuman (2020)** — *Black Hole Hunting with LISA* <br>[arXiv:2005.03610](https://arxiv.org/abs/2005.03610) · [PDF](reference/paper_about_MBHB/01_LDC_MLDC_challenges_and_search_pipelines/2005.03610_Cornish2020_Black_Hole_Hunting_with_LISA_PRD101-124008.pdf) | Cornish & Shuman: MBHB search and PE on the LDC1 (Radler) MBHB data. | The original Radler MBHB analysis; it describes the dataset and the expected posterior structure. | ✓ |
| 8 | **Jan et al. (2024)** — *Adapting a novel framework for rapid inference of massive black hole binaries for LISA* <br>[arXiv:2410.15542](https://arxiv.org/abs/2410.15542) · [PDF](reference/paper_about_MBHB/02_parameter_estimation/2410.15542_Jan2024_Adapting_a_novel_framework_for_rapid_inference_of_massive_black_hole_b.pdf) | RIFT adapted to LISA (NRHybSur3dq8 injection recovery in ~20 h); analyses the **zero-noise** LDC-1A (Radler) data and the blind, noisy LDC-2A (Sangria) data in ~10 h. | An independent Radler posterior with run times to quote; note that it uses the noiseless data, unlike our analysis (see Section 2). | ✓ |
| 9 | **Bhardwaj et al. (2023)** — *Peregrine: Sequential simulation-based inference for gravitational wave signals* <br>[arXiv:2304.02035](https://arxiv.org/abs/2304.02035) · [PDF](reference/SBI_and_statistical_methods/SBI_for_GW_ground_based/2304.02035_Bhardwaj2023_Peregrine_Sequential_simulation_based_inference_for_gravitational_wave.pdf) | Peregrine: sequential SBI (TMNRE) for ground-based GW signals. | Our method lineage: truncated sequential SBI (TMNRE with swyft, which Falcon grew out of). Explain the difference: TMNRE uses box-shaped marginal truncation that only shrinks, while ours uses flow level-set regions that can also expand. | ✓ |
| 10 | **Dax et al. (2023)** — *Flow Matching for Scalable Simulation-Based Inference* <br>[arXiv:2305.17161](https://arxiv.org/abs/2305.17161) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/2305.17161_Dax2023_Flow_Matching_for_Scalable_Simulation_Based_Inference.pdf) | Flow Matching Posterior Estimation (FMPE) for scalable SBI, demonstrated on GW inference. | The method reference for our flow-matching posterior estimator. | ✓ |
| 11 | **Deistler et al. (2022)** — *Truncated proposals for scalable and hassle-free simulation-based inference* <br>[arXiv:2210.04815](https://arxiv.org/abs/2210.04815) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/2210.04815_Deistler2022_Truncated_proposals_for_scalable_and_hassle_free_simulation_based_infe.pdf) | TSNPE: round-based NPE whose proposal is the prior truncated to the HPR of the current posterior, so no proposal correction is needed. Includes coverage tests. | The closest published algorithm to ours. Section 0 lists the differences: hysteretic expand/contract ladder, frozen nested regions, marginal-flow importance resampling, buffer pruning and round acceptance. | ✓ |

Optional extras if time allows:

- **Marsat et al. (2020)**, *Exploring the Bayesian parameter estimation of binary black holes with LISA* — [arXiv:2003.00357](https://arxiv.org/abs/2003.00357) · [PDF](reference/paper_about_MBHB/02_parameter_estimation/2003.00357_Marsat2020_Exploring_the_Bayesian_parameter_estimation_of_binary_black_holes_with.pdf). MBHB posterior structure and sky/inclination degeneracies with LISA; already cited 8 times in the draft. (In draft: ✓)
- **Martín Vílchez & Sopuerta (2025)**, *Simulation-based Inference of Massive Black Hole Binaries using Sequential Neural Likelihood* — [arXiv:2509.13842](https://arxiv.org/abs/2509.13842) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2509.13842_V%C3%ADlchez2025_Simulation_based_Inference_of_Massive_Black_Hole_Binaries_using_Sequen.pdf). Companion SNL-for-MBHB paper by Martín Vílchez et al. (In draft: ✓)
- **Liang et al. (2026)**, *FluxMC: Rapid and High-Fidelity Inference for Space-Based Gravitational-Wave Observations* — [arXiv:2604.04957](https://arxiv.org/abs/2604.04957) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2604.04957_Liang2026_FluxMC_Rapid_and_High_Fidelity_Inference_for_Space_Based_Gravitational.pdf). FluxMC: flow matching combined with PTMCMC for MBHBs (already cited). (In draft: ✓)

## 2. LISA Data Challenge Radler (LDC1-1) MBHB: reference summary

Our data set is the single MBHB of LDC1-1. The challenge is called Radler, and some papers call this data set LDC-1A.

**How the list was made (2026-12-02):**
- INSPIRE full-text searches for "Radler", "LDC-1A", "LDC1-1" and "LDC1A", combined with "massive black hole".
- All papers citing Cornish & Shuman (2020), Katz (2022), Jan et al. (2024) and Strub et al. (2024).
- A web search.

Each candidate was checked in its full text. Only the papers in the first table analyse the Radler MBHB data themselves.

### Analyses of the Radler MBHB data

| Paper | Data analysed | Method | Result | Cost (as stated) | In draft |
|---|---|---|---|---|---|
| Cornish & Shuman (2020), *Black Hole Hunting with LISA* — [arXiv:2005.03610](https://arxiv.org/abs/2005.03610) · [PDF](reference/paper_about_MBHB/01_LDC_MLDC_challenges_and_search_pipelines/2005.03610_Cornish2020_Black_Hole_Hunting_with_LISA_PRD101-124008.pdf) | The full LDC1-1 data set (2^22 samples of 10 s), searched in 16 month-long chunks | Search, then parameter estimation with a heterodyned likelihood and replica-exchange MCMC | Posterior samples | Not stated in the paper; Zhao et al. (2022) quote "a few core-hours" | ✓ |
| Katz (2022), *A fully-automated end-to-end pipeline for massive black hole binary signal extraction from LISA data* — [arXiv:2111.01064](https://arxiv.org/abs/2111.01064) · [PDF](reference/paper_about_MBHB/01_LDC_MLDC_challenges_and_search_pipelines/2111.01064_Katz2021_A_fully_automated_end_to_end_pipeline_for_massive_black_hole_binary_si.pdf) | Both LDC-1A data streams (noiseless and noisy); also a self-injected PhenomHM signal with the Radler parameters | Automated GPU pipeline (BBHx): brute-force likelihood search, then MCMC | Posteriors for both data streams | "Tens of minutes" from random starting points to the converged posterior | ✓ |
| Jan et al. (2024), *Adapting a novel framework for rapid inference of massive black hole binaries for LISA* — [arXiv:2410.15542](https://arxiv.org/abs/2410.15542) · [PDF](reference/paper_about_MBHB/02_parameter_estimation/2410.15542_Jan2024_Adapting_a_novel_framework_for_rapid_inference_of_massive_black_hole_b.pdf) | The zero-noise LDC-1A data set (also LDC-2A Sangria) | RIFT adapted to LISA | Posteriors | About 10 h for the Radler and Sangria analyses, without specialized hardware | ✓ |
| Strub et al. (2024), *Global Analysis of LISA Data with Galactic Binaries and Massive Black Hole Binaries* — [arXiv:2403.15318](https://arxiv.org/abs/2403.15318) · [PDF](reference/paper_about_MBHB/04_global_fit/2403.15318_Strub2024_Global_Analysis_of_LISA_Data_with_Galactic_Binaries_and_Massive_Black.pdf) | LDC1-1 noise, with the MBHB signal subtracted and re-injected with BBHx at the catalogue parameters (to avoid simulator differences) | The MBHB algorithm of their global-fit pipeline | Point estimates with Fisher-matrix uncertainties; no posterior sampling | Not stated | ✓ |
| Baker & Marsat, LDC1-1 submission (no paper) | The full LDC1-1 data set, noisy and noiseless | PhenomD with the full Fourier-domain response, PTMCMC | Posterior samples on the LDC website; this is the reference posterior in our paper | — | cite the LDC release (`LDCRadler:2019`) |
| **This work** | One day around the merger of the noisy LDC1-1 data, *A* and *E* channels | Truncated sequential flow-matching SBI, refinement and NIS | Importance-weighted posterior (ESS 57.8%) | About 80 min on one H100 | — |

### Papers that use Radler, but not its MBHB data

| Paper | How it relates to Radler | In draft |
|---|---|---|
| Marsat et al. (2021), [arXiv:2003.00357](https://arxiv.org/abs/2003.00357) | Source parameters drawn from the Radler LDC population; own simulations | ✓ |
| Martín Vílchez & Sopuerta (2024), [arXiv:2406.00565](https://arxiv.org/abs/2406.00565) | A Radler-like set-up (Spritz MBHB-1 parameters, Keplerian orbits, second-generation TDI); own simulations | ✓ |
| Cornish (2021), [arXiv:2110.06238](https://arxiv.org/abs/2110.06238) | Extends the Radler MBHB search of Cornish & Shuman to Sangria | ✓ |
| Ruan et al. (2021), [arXiv:2111.14546](https://arxiv.org/abs/2111.14546) | Training data generated with the LDC-1 code; tested on Sangria | ✓ |
| Zhao et al. (2022), [arXiv:2207.07414](https://arxiv.org/abs/2207.07414) | Tested on LDC-2a; only quotes the cost of the Radler analysis | ✓ |
| Lackeos et al. (2023), [arXiv:2308.12827](https://arxiv.org/abs/2308.12827) · [PDF](reference/other_LISA_sources/galactic_binaries/2308.12827_Lackeos2023_The_LISA_Data_Challenge_Radler_Analysis_and_Time_dependent_Ultra_compac.pdf) | Analysis of the Radler **Galactic-binary** data set, not the MBHB (added to this repository on 2026-12-02) | **✗** |
| Baghi (2022), [arXiv:2204.12142](https://arxiv.org/abs/2204.12142) | Overview of the LDC, including Radler | ✓ |

### What this means for our paper

- **SBI on the official data.** We found no SBI or neural-posterior analysis of the official Radler MBHB data (checked again on 2026-12-02). If the paper says so, use "to our knowledge".
- **Noisy-data posteriors.** Only two published analyses give posteriors for the noisy Radler MBHB data: Cornish & Shuman (2020) and Katz (2022). Jan et al. (2024) used the zero-noise data, and Strub et al. (2024) re-injected the signal and reported Fisher uncertainties. Together with the Baker & Marsat MCMC, these are the natural comparisons for our Radler result.
- **Data span.** All of them use the full data set of about 486 days; we use one day. This matters when comparing posterior widths, for example in the chirp mass.
- **In the draft (2026-12-02).** The introduction has one sentence on the Radler MBHB:
  - it cites the four analyses above (Cornish & Shuman, Katz, Jan et al., Strub et al.);
  - it cites the LDC release for the reference MCMC posterior.

  It now keeps the Sangria MBHB analyses (Weaving et al., Hoy & Nuttall, Jan et al.) separate; an earlier draft had listed them as "LDC data sets" together with Radler. The detailed comparison of the posteriors and run times belongs in the Radler section, against Katz (2022) and the Baker & Marsat MCMC.

## 3. MBHB parameter inference on LISA Data Challenge data

> **Radler (LDC-1A / LDC1-1), our data set:** see Section 2. It lists every analysis of the Radler MBHB data and what exactly each one analysed (noisy, noiseless or re-injected data), the papers that only use Radler parameters or other Radler data sets, and the Baker & Marsat reference posterior (no paper; cite the LDC release).

### Sangria (LDC-2A): 15 MBHBs and Galactic binaries

| arXiv | Paper | What was done | In draft |
|---|---|---|---|
| [arXiv:2110.06238](https://arxiv.org/abs/2110.06238) · [PDF](reference/paper_about_MBHB/01_LDC_MLDC_challenges_and_search_pipelines/2110.06238_Cornish2021_Low_Latency_Detection_of_Massive_Black_Hole_Binaries.pdf) | Cornish (2021), *Low Latency Detection of Massive Black Hole Binaries* | low-latency MBHB detection and characterization | ✓ |
| [arXiv:2301.03673](https://arxiv.org/abs/2301.03673) · [PDF](reference/paper_about_MBHB/04_global_fit/2301.03673_Littenberg2023_Prototype_Global_Analysis_of_LISA_Data_with_Multiple_Source_Types.pdf) | Littenberg & Cornish (2023), *Prototype Global Analysis of LISA Data with Multiple Source Types* | GLASS prototype global fit including MBHB posteriors | ✓ |
| [arXiv:2306.16429](https://arxiv.org/abs/2306.16429) · [PDF](reference/paper_about_MBHB/01_LDC_MLDC_challenges_and_search_pipelines/2306.16429_Weaving2023_Adapting_the_PyCBC_pipeline_to_find_and_infer_the_properties_of_gravit.pdf) | Weaving et al. (2023), *Adapting the PyCBC pipeline to find and infer the properties of gravitational waves from massive black hole binaries in LISA* | PyCBC adapted for MBHB search and PE | ✓ |
| [arXiv:2312.13039](https://arxiv.org/abs/2312.13039) · [PDF](reference/paper_about_MBHB/02_parameter_estimation/2312.13039_Hoy2023_BILBY_in_space_Bayesian_inference_for_transient_gravitational_wave_sig.pdf) | Hoy & Nuttall (2023), *BILBY in space: Bayesian inference for transient gravitational-wave signals observed with LISA* | Bilby nested sampling of Sangria MBHBs | ✓ |
| [arXiv:2403.15318](https://arxiv.org/abs/2403.15318) · [PDF](reference/paper_about_MBHB/04_global_fit/2403.15318_Strub2024_Global_Analysis_of_LISA_Data_with_Galactic_Binaries_and_Massive_Black.pdf) | Strub et al. (2024), *Global Analysis of LISA Data with Galactic Binaries and Massive Black Hole Binaries* | global fit (Galactic binaries + MBHBs) | ✓ |
| [arXiv:2405.04690](https://arxiv.org/abs/2405.04690) · [PDF](reference/paper_about_MBHB/04_global_fit/2405.04690_Katz2024_An_efficient_GPU_accelerated_multi_source_global_fit_pipeline_for_LISA.pdf) | Katz et al. (2024), *An efficient GPU-accelerated multi-source global fit pipeline for LISA data analysis* | GPU global fit with MBHB posteriors for all injected MBHBs | ✓ |
| [arXiv:2410.15542](https://arxiv.org/abs/2410.15542) · [PDF](reference/paper_about_MBHB/02_parameter_estimation/2410.15542_Jan2024_Adapting_a_novel_framework_for_rapid_inference_of_massive_black_hole_b.pdf) | Jan et al. (2024), *Adapting a novel framework for rapid inference of massive black hole binaries for LISA* | blind LDC-2A MBHB inference | ✓ |
| [arXiv:2501.10277](https://arxiv.org/abs/2501.10277) · [PDF](reference/paper_about_MBHB/04_global_fit/2501.10277_Deng2025_Modular_global_fit_pipeline_for_LISA_data_analysis.pdf) | Deng et al. (2025), *Modular global-fit pipeline for LISA data analysis* | modular global-fit pipeline | ✓ |
| [arXiv:2504.11322](https://arxiv.org/abs/2504.11322) · [PDF](reference/paper_about_MBHB/01_LDC_MLDC_challenges_and_search_pipelines/2504.11322_Deng2025_Fast_detection_and_reconstruction_of_merging_Massive_Black_Hole_Binary.pdf) | Deng et al. (2025), *Fast detection and reconstruction of merging Massive Black Hole Binary signals* | fast MBHB detection and signal reconstruction (not full PE) | **✗** |
| [arXiv:2505.09446](https://arxiv.org/abs/2505.09446) · [PDF](reference/paper_about_MBHB/01_LDC_MLDC_challenges_and_search_pipelines/2505.09446_Chen2025_Evaluating_statistical_significance_for_massive_black_hole_binary_merg.pdf) | Chen et al. (2025), *Evaluating statistical significance for massive black hole binary mergers with space-based gravitational wave detectors* | detection significance of MBHBs (not PE) | **✗** |

### Spritz (LDC-2B): gaps and glitches

| arXiv | Paper | What was done | In draft |
|---|---|---|---|
| [arXiv:2411.13402](https://arxiv.org/abs/2411.13402) · [PDF](reference/paper_about_MBHB/01_LDC_MLDC_challenges_and_search_pipelines/2411.13402_Castelli2024_Extraction_of_gravitational_wave_signals_from_LISA_data_in_the_presenc.pdf) | Castelli et al. (2024), *Extraction of gravitational wave signals from LISA data in the presence of artifacts* | Galactic-binary and MBHB parameter estimation with gaps and glitches | **✗** |
| [arXiv:2405.11340](https://arxiv.org/abs/2405.11340) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2405.11340_Houba2024_Detection_and_Prediction_of_Future_Massive_Black_Hole_Mergers_with_Mac.pdf) | Houba et al. (2024), *Detection and Prediction of Future Massive Black Hole Mergers with Machine Learning and Truncated Waveforms* | ML detection and merger-time prediction (not PE) | ✓ |

### LDC-like set-ups on self-simulated data (not the official datasets)

| arXiv | Paper | What was done | In draft |
|---|---|---|---|
| [arXiv:2406.00565](https://arxiv.org/abs/2406.00565) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2406.00565_V%C3%ADlchez2024_Efficient_Massive_Black_Hole_Binary_parameter_estimation_for_LISA_usin.pdf) | Martín Vílchez & Sopuerta (2024), *Efficient Massive Black Hole Binary parameter estimation for LISA using Sequential Neural Likelihood* | SNL; source parameters from Spritz MBHB-1, Radler-like noise | ✓ |
| [arXiv:2111.14546](https://arxiv.org/abs/2111.14546) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2111.14546_Ruan2021_Rapid_search_for_massive_black_hole_binary_coalescences_using_deep_lea.pdf) | Ruan et al. (2021), *Rapid search for massive black hole binary coalescences using deep learning* | deep-learning search on a year of LDC-style data | ✓ |
| [arXiv:2307.14844](https://arxiv.org/abs/2307.14844) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2307.14844_Ruan2023_Parameter_inference_for_coalescing_massive_black_hole_binaries_using_d.pdf) | Ruan et al. (2023), *Parameter inference for coalescing massive black hole binaries using deep learning* | deep-learning PE with LDC waveform codes | ✓ |
| [arXiv:2003.00357](https://arxiv.org/abs/2003.00357) · [PDF](reference/paper_about_MBHB/02_parameter_estimation/2003.00357_Marsat2020_Exploring_the_Bayesian_parameter_estimation_of_binary_black_holes_with.pdf) | Marsat et al. (2020), *Exploring the Bayesian parameter estimation of binary black holes with LISA* | Bayesian PE with sources drawn from the Radler population | ✓ |

## 4. Papers using methods similar to ours

### Sequential / truncated SBI (closest to our round-based truncated scheme)

| arXiv | Paper | In draft |
|---|---|---|
| [arXiv:2510.13997](https://arxiv.org/abs/2510.13997) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/2510.13997_Lyu2025_Dynamic_SBI_Round_free_Sequential_Simulation_Based_Inference_with_Adap.pdf) | Lyu et al. (2025), *Dynamic SBI: Round-free Sequential Simulation-Based Inference with Adaptive Datasets* | ✓ |
| [arXiv:2406.00565](https://arxiv.org/abs/2406.00565) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2406.00565_V%C3%ADlchez2024_Efficient_Massive_Black_Hole_Binary_parameter_estimation_for_LISA_usin.pdf) | Martín Vílchez & Sopuerta (2024), *Efficient Massive Black Hole Binary parameter estimation for LISA using Sequential Neural Likelihood* | ✓ |
| [arXiv:2509.13842](https://arxiv.org/abs/2509.13842) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2509.13842_V%C3%ADlchez2025_Simulation_based_Inference_of_Massive_Black_Hole_Binaries_using_Sequen.pdf) | Martín Vílchez & Sopuerta (2025), *Simulation-based Inference of Massive Black Hole Binaries using Sequential Neural Likelihood* | ✓ |
| [arXiv:2304.02035](https://arxiv.org/abs/2304.02035) · [PDF](reference/SBI_and_statistical_methods/SBI_for_GW_ground_based/2304.02035_Bhardwaj2023_Peregrine_Sequential_simulation_based_inference_for_gravitational_wave.pdf) | Bhardwaj et al. (2023), *Peregrine: Sequential simulation-based inference for gravitational wave signals* | ✓ |
| [arXiv:2505.16795](https://arxiv.org/abs/2505.16795) · [PDF](reference/SBI_and_statistical_methods/SBI_for_other_LISA_sources/2505.16795_Cole2025_Sequential_simulation_based_inference_for_extreme_mass_ratio_inspirals.pdf) | Cole et al. (2025), *Sequential simulation-based inference for extreme mass ratio inspirals* | ✓ |
| [arXiv:2107.01214](https://arxiv.org/abs/2107.01214) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/2107.01214_Miller2021_Truncated_Marginal_Neural_Ratio_Estimation.pdf) | Miller et al. (2021), *Truncated Marginal Neural Ratio Estimation* | ✓ |
| [arXiv:2210.04815](https://arxiv.org/abs/2210.04815) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/2210.04815_Deistler2022_Truncated_proposals_for_scalable_and_hassle_free_simulation_based_infe.pdf) | Deistler et al. (2022), *Truncated proposals for scalable and hassle-free simulation-based inference* | ✓ |
| [arXiv:1905.07488](https://arxiv.org/abs/1905.07488) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/1905.07488_Greenberg2019_Automatic_Posterior_Transformation_for_Likelihood_Free_Inference.pdf) | Greenberg et al. (2019), *Automatic Posterior Transformation for Likelihood-Free Inference* | ✓ |
| [arXiv:1805.07226](https://arxiv.org/abs/1805.07226) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/1805.07226_Papamakarios2018_Sequential_Neural_Likelihood_Fast_Likelihood_free_Inference_with_Autor.pdf) | Papamakarios et al. (2018), *Sequential Neural Likelihood: Fast Likelihood-free Inference with Autoregressive Flows* | ✓ |
| [arXiv:1605.06376](https://arxiv.org/abs/1605.06376) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/1605.06376_Papamakarios2016_Fast_free_Inference_of_Simulation_Models_with_Bayesian_Conditional_Den.pdf) | Papamakarios & Murray (2016), *Fast $ε$-free Inference of Simulation Models with Bayesian Conditional Density Estimation* | ✓ |

### Flow matching and continuous flows for posterior estimation

| arXiv | Paper | In draft |
|---|---|---|
| [arXiv:2305.17161](https://arxiv.org/abs/2305.17161) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/2305.17161_Dax2023_Flow_Matching_for_Scalable_Simulation_Based_Inference.pdf) | Dax et al. (2023), *Flow Matching for Scalable Simulation-Based Inference* | ✓ |
| [arXiv:2407.07125](https://arxiv.org/abs/2407.07125) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2407.07125_Liang2024_Rapid_Parameter_Estimation_for_Merging_Massive_Black_Hole_Binaries_Usi.pdf) | Liang et al. (2024), *Rapid Parameter Estimation for Merging Massive Black Hole Binaries Using Continuous Normalizing Flows* | ✓ |
| [arXiv:2512.18290](https://arxiv.org/abs/2512.18290) · [PDF](reference/SBI_and_statistical_methods/SBI_for_other_LISA_sources/2512.18290_Mao2025_Wavelet_domain_flow_matching_posterior_estimation_for_LISA_signals_wit.pdf) | Mao et al. (2025), *Wavelet-domain flow-matching posterior estimation for LISA signals with data gaps* | ✓ |
| [arXiv:2611.30872](https://arxiv.org/abs/2611.30872) · [PDF](reference/SBI_and_statistical_methods/SBI_for_other_LISA_sources/2611.30872_Sartor2026_Joint_Flow_Matching_Posteriors_for_Overlapping_LISA_Galactic_Binaries.pdf) | Sartor & Mentasti (2026), *Joint Flow-Matching Posteriors for Overlapping LISA Galactic Binaries* | ✓ |
| [arXiv:2604.04957](https://arxiv.org/abs/2604.04957) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2604.04957_Liang2026_FluxMC_Rapid_and_High_Fidelity_Inference_for_Space_Based_Gravitational.pdf) | Liang et al. (2026), *FluxMC: Rapid and High-Fidelity Inference for Space-Based Gravitational-Wave Observations* | ✓ |

### Amortized neural inference for MBHBs with learned data embeddings

| arXiv | Paper | In draft |
|---|---|---|
| [arXiv:2603.20431](https://arxiv.org/abs/2603.20431) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2603.20431_Spadaro2026_Accurate_and_efficient_simulation_based_inference_for_massive_black_ho.pdf) | Spadaro et al. (2026), *Accurate and efficient simulation-based inference for massive black-hole binaries with LISA* | ✓ |
| [arXiv:2611.26411](https://arxiv.org/abs/2611.26411) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2611.26411_Srinivasan2026_Low_Latency_Alerts_of_Massive_Black_Hole_Binaries_in_LISA.pdf) | Srinivasan et al. (2026), *Low-Latency Alerts of Massive Black Hole Binaries in LISA* | ✓ |
| [arXiv:2604.24330](https://arxiv.org/abs/2604.24330) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2604.24330_Zhang2026_Pre_localization_of_Massive_Black_Hole_Binaries_in_the_Millihertz_Band.pdf) | Zhang et al. (2026), *Pre-localization of Massive Black Hole Binaries in the Millihertz Band* | ✓ |
| [arXiv:2604.13867](https://arxiv.org/abs/2604.13867) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2604.13867_Sun2026_Robust_parameter_inference_for_Taiji_via_time_frequency_contrastive_le.pdf) | Sun et al. (2026), *Robust parameter inference for Taiji via time-frequency contrastive learning and normalizing flows* | ✓ |
| [arXiv:2308.05510](https://arxiv.org/abs/2308.05510) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2308.05510_Du2023_Advancing_Space_Based_Gravitational_Wave_Astronomy_Rapid_Parameter_Est.pdf) | Du et al. (2023), *Advancing Space-Based Gravitational Wave Astronomy: Rapid Parameter Estimation via Normalizing Flows* | ✓ |
| [arXiv:2307.14844](https://arxiv.org/abs/2307.14844) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2307.14844_Ruan2023_Parameter_inference_for_coalescing_massive_black_hole_binaries_using_d.pdf) | Ruan et al. (2023), *Parameter inference for coalescing massive black hole binaries using deep learning* | ✓ |
| [arXiv:2502.09266](https://arxiv.org/abs/2502.09266) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2502.09266_Sun2025_Accelerating_Bayesian_Sampling_for_Massive_Black_Hole_Binaries_with_Pr.pdf) | Sun et al. (2025), *Accelerating Bayesian Sampling for Massive Black Hole Binaries with Prior Constraints from Conditional Variational Autoencoder* | ✓ |

### Neural posteriors corrected by importance sampling

| arXiv | Paper | In draft |
|---|---|---|
| [arXiv:2210.05686](https://arxiv.org/abs/2210.05686) · [PDF](reference/SBI_and_statistical_methods/SBI_for_GW_ground_based/2210.05686_Dax2022_Neural_Importance_Sampling_for_Rapid_and_Reliable_Gravitational_Wave_I.pdf) | Dax et al. (2022), *Neural Importance Sampling for Rapid and Reliable Gravitational-Wave Inference* | ✓ |
| [arXiv:2611.26411](https://arxiv.org/abs/2611.26411) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2611.26411_Srinivasan2026_Low_Latency_Alerts_of_Massive_Black_Hole_Binaries_in_LISA.pdf) | Srinivasan et al. (2026), *Low-Latency Alerts of Massive Black Hole Binaries in LISA* | ✓ |

### SBI for other LISA sources (same community)

| arXiv | Paper | In draft |
|---|---|---|
| [arXiv:2309.07954](https://arxiv.org/abs/2309.07954) · [PDF](reference/SBI_and_statistical_methods/SBI_for_other_LISA_sources/2309.07954_Alvey2023_SBI_for_SGWB_data_analysis.pdf) | Alvey et al. (2023), *Simulation-based inference for stochastic gravitational wave background data analysis* | ✓ |
| [arXiv:2408.00832](https://arxiv.org/abs/2408.00832) · [PDF](reference/SBI_and_statistical_methods/SBI_for_other_LISA_sources/2408.00832_Alvey2024_Time_dependent_instrumental_noise_for_LISA_SGWB_SBI.pdf) | Alvey et al. (2024), *Leveraging Time-Dependent Instrumental Noise for LISA SGWB Analysis* | ✓ |
| [arXiv:2309.08430](https://arxiv.org/abs/2309.08430) · [PDF](reference/SBI_and_statistical_methods/SBI_for_other_LISA_sources/2309.08430_Dimitriou2023_Fast_Likelihood_free_Reconstruction_of_Gravitational_Wave_Backgrounds.pdf) | Dimitriou et al. (2023), *Fast Likelihood-free Reconstruction of Gravitational Wave Backgrounds* | ✓ |
| [arXiv:2611.27848](https://arxiv.org/abs/2611.27848) · [PDF](reference/SBI_and_statistical_methods/SBI_for_other_LISA_sources/2611.27848_Cuceu2026_Diffusing_the_assumptions_towards_realistic_LISA_stochastic_component.pdf) | Cuceu et al. (2026), *Diffusing the assumptions: towards realistic LISA stochastic component separation with physics-aware simulation-based inference* | ✓ |
| [arXiv:2402.13701](https://arxiv.org/abs/2402.13701) · [PDF](reference/SBI_and_statistical_methods/SBI_for_other_LISA_sources/2402.13701_Korsakova2024_Neural_density_estimation_for_Galactic_Binaries_in_LISA_data_analysis.pdf) | Korsakova et al. (2024), *Neural density estimation for Galactic Binaries in LISA data analysis* | ✓ |
| [arXiv:2606.29039](https://arxiv.org/abs/2606.29039) · [PDF](reference/SBI_and_statistical_methods/SBI_for_other_LISA_sources/2606.29039_Delmond2026_Neural_posterior_estimation_of_Galactic_Binary_signals_for_the_LISA_mi.pdf) | Delmond et al. (2026), *Neural posterior estimation of Galactic Binary signals for the LISA mission* | ✓ |
| [arXiv:2506.22543](https://arxiv.org/abs/2506.22543) · [PDF](reference/SBI_and_statistical_methods/SBI_for_other_LISA_sources/2506.22543_Srinivasan2025_Simulation_based_population_inference_of_LISA_s_Galactic_binaries_Bypa.pdf) | Srinivasan et al. (2025), *Simulation-based population inference of LISA's Galactic binaries: Bypassing the global fit* | ✓ |
| [arXiv:2611.30872](https://arxiv.org/abs/2611.30872) · [PDF](reference/SBI_and_statistical_methods/SBI_for_other_LISA_sources/2611.30872_Sartor2026_Joint_Flow_Matching_Posteriors_for_Overlapping_LISA_Galactic_Binaries.pdf) | Sartor & Mentasti (2026), *Joint Flow-Matching Posteriors for Overlapping LISA Galactic Binaries* | ✓ |
| [arXiv:2505.16795](https://arxiv.org/abs/2505.16795) · [PDF](reference/SBI_and_statistical_methods/SBI_for_other_LISA_sources/2505.16795_Cole2025_Sequential_simulation_based_inference_for_extreme_mass_ratio_inspirals.pdf) | Cole et al. (2025), *Sequential simulation-based inference for extreme mass ratio inspirals* | ✓ |

### Foundational ML inference for GW (ground-based)

| arXiv | Paper | In draft |
|---|---|---|
| [arXiv:1909.05966](https://arxiv.org/abs/1909.05966) · [PDF](reference/SBI_and_statistical_methods/SBI_for_GW_ground_based/1909.05966_Chua2019_Learning_Bayesian_posteriors_with_neural_networks_for_gravitational_wa.pdf) | Chua & Vallisneri (2019), *Learning Bayesian posteriors with neural networks for gravitational-wave inference* | ✓ |
| [arXiv:2002.07656](https://arxiv.org/abs/2002.07656) · [PDF](reference/SBI_and_statistical_methods/SBI_for_GW_ground_based/2002.07656_Green2020_Gravitational_wave_parameter_estimation_with_autoregressive_neural_net.pdf) | Green et al. (2020), *Gravitational-wave parameter estimation with autoregressive neural network flows* | ✓ |
| [arXiv:2008.03312](https://arxiv.org/abs/2008.03312) · [PDF](reference/SBI_and_statistical_methods/SBI_for_GW_ground_based/2008.03312_Green2020_Complete_parameter_inference_for_GW150914_using_deep_learning.pdf) | Green & Gair (2020), *Complete parameter inference for GW150914 using deep learning* | ✓ |
| [arXiv:2106.12594](https://arxiv.org/abs/2106.12594) · [PDF](reference/SBI_and_statistical_methods/SBI_for_GW_ground_based/2106.12594_Dax2021_Real_time_gravitational_wave_science_with_neural_posterior_estimation.pdf) | Dax et al. (2021), *Real-time gravitational-wave science with neural posterior estimation* | ✓ |
| [arXiv:2111.13139](https://arxiv.org/abs/2111.13139) · [PDF](reference/SBI_and_statistical_methods/SBI_for_GW_ground_based/2111.13139_Dax2021_Group_equivariant_neural_posterior_estimation.pdf) | Dax et al. (2021), *Group equivariant neural posterior estimation* | **✗** |
| [arXiv:2407.09602](https://arxiv.org/abs/2407.09602) · [PDF](reference/SBI_and_statistical_methods/SBI_for_GW_ground_based/2407.09602_Dax2024_Real_time_gravitational_wave_inference_for_binary_neutron_stars_using.pdf) | Dax et al. (2024), *Real-time gravitational-wave inference for binary neutron stars using machine learning* | ✓ |
| [arXiv:2308.06318](https://arxiv.org/abs/2308.06318) · [PDF](reference/SBI_and_statistical_methods/SBI_for_GW_ground_based/2308.06318_Alvey2023_What_to_do_when_things_get_crowded_Scalable_joint_analysis_of_overlapp.pdf) | Alvey et al. (2023), *What to do when things get crowded? Scalable joint analysis of overlapping gravitational wave signals* | **✗** |

### SBI methodology and validation

| arXiv | Paper | In draft |
|---|---|---|
| [arXiv:1911.01429](https://arxiv.org/abs/1911.01429) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/1911.01429_Cranmer2019_The_frontier_of_simulation_based_inference.pdf) | Cranmer et al. (2019), *The frontier of simulation-based inference* | ✓ |
| [arXiv:2101.04653](https://arxiv.org/abs/2101.04653) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/2101.04653_Lueckmann2021_Benchmarking_Simulation_Based_Inference.pdf) | Lueckmann et al. (2021), *Benchmarking Simulation-Based Inference* | ✓ |
| [arXiv:1804.06788](https://arxiv.org/abs/1804.06788) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/1804.06788_Talts2018_Validating_Bayesian_Inference_Algorithms_with_Simulation_Based_Calibra.pdf) | Talts et al. (2018), *Validating Bayesian Inference Algorithms with Simulation-Based Calibration* | ✓ |
| [arXiv:2110.06581](https://arxiv.org/abs/2110.06581) · [PDF](reference/SBI_and_statistical_methods/SBI_methods_general/2110.06581_Hermans2021_A_Trust_Crisis_In_Simulation_Based_Inference_Your_Posterior_Approximat.pdf) | Hermans et al. (2021), *A Trust Crisis In Simulation-Based Inference? Your Posterior Approximations Can Be Unfaithful* | ✓ |

## 5. Citation checklist: all ML / SBI work on MBHBs for space-based detectors

SBI-for-MBHB researchers will check for these first. We recommend citing all of them, at least as a group sentence in the introduction.

| arXiv | Paper | In draft |
|---|---|---|
| [arXiv:2111.14546](https://arxiv.org/abs/2111.14546) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2111.14546_Ruan2021_Rapid_search_for_massive_black_hole_binary_coalescences_using_deep_lea.pdf) | Ruan et al. (2021), *Rapid search for massive black hole binary coalescences using deep learning* | ✓ |
| [arXiv:2207.07414](https://arxiv.org/abs/2207.07414) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2207.07414_Zhao2022_Space_based_gravitational_wave_signal_detection_and_extraction_with_de.pdf) | Zhao et al. (2022), *Space-based gravitational wave signal detection and extraction with deep neural network* | ✓ |
| [arXiv:2307.14844](https://arxiv.org/abs/2307.14844) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2307.14844_Ruan2023_Parameter_inference_for_coalescing_massive_black_hole_binaries_using_d.pdf) | Ruan et al. (2023), *Parameter inference for coalescing massive black hole binaries using deep learning* | ✓ |
| [arXiv:2308.05510](https://arxiv.org/abs/2308.05510) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2308.05510_Du2023_Advancing_Space_Based_Gravitational_Wave_Astronomy_Rapid_Parameter_Est.pdf) | Du et al. (2023), *Advancing Space-Based Gravitational Wave Astronomy: Rapid Parameter Estimation via Normalizing Flows* | ✓ |
| [arXiv:2402.13091](https://arxiv.org/abs/2402.13091) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2402.13091_Xu2024_Gravitational_Wave_Signal_Extraction_Against_Non_Stationary_Instrument.pdf) | Xu et al. (2024), *Gravitational Wave Signal Extraction Against Non-Stationary Instrumental Noises with Deep Neural Network* | ✓ |
| [arXiv:2402.16282](https://arxiv.org/abs/2402.16282) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2402.16282_Ruan2024_Premerger_detection_of_massive_black_hole_binaries_using_deep_learning.pdf) | Ruan & Guo (2024), *Premerger detection of massive black hole binaries using deep learning* | ✓ |
| [arXiv:2405.11340](https://arxiv.org/abs/2405.11340) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2405.11340_Houba2024_Detection_and_Prediction_of_Future_Massive_Black_Hole_Mergers_with_Mac.pdf) | Houba et al. (2024), *Detection and Prediction of Future Massive Black Hole Mergers with Machine Learning and Truncated Waveforms* | ✓ |
| [arXiv:2406.00565](https://arxiv.org/abs/2406.00565) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2406.00565_V%C3%ADlchez2024_Efficient_Massive_Black_Hole_Binary_parameter_estimation_for_LISA_usin.pdf) | Martín Vílchez & Sopuerta (2024), *Efficient Massive Black Hole Binary parameter estimation for LISA using Sequential Neural Likelihood* | ✓ |
| [arXiv:2407.07125](https://arxiv.org/abs/2407.07125) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2407.07125_Liang2024_Rapid_Parameter_Estimation_for_Merging_Massive_Black_Hole_Binaries_Usi.pdf) | Liang et al. (2024), *Rapid Parameter Estimation for Merging Massive Black Hole Binaries Using Continuous Normalizing Flows* | ✓ |
| [arXiv:2410.08788](https://arxiv.org/abs/2410.08788) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2410.08788_Xu2024_Gravitational_Wave_Signal_Denoising_and_Merger_Time_Prediction_By_Deep.pdf) | Xu et al. (2024), *Gravitational Wave Signal Denoising and Merger Time Prediction By Deep Neural Network* | ✓ |
| [arXiv:2502.09266](https://arxiv.org/abs/2502.09266) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2502.09266_Sun2025_Accelerating_Bayesian_Sampling_for_Massive_Black_Hole_Binaries_with_Pr.pdf) | Sun et al. (2025), *Accelerating Bayesian Sampling for Massive Black Hole Binaries with Prior Constraints from Conditional Variational Autoencoder* | ✓ |
| [arXiv:2503.10398](https://arxiv.org/abs/2503.10398) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2503.10398_Houba2025_Deep_source_separation_of_overlapping_gravitational_wave_signals_and_n.pdf) | Houba (2025), *Deep source separation of overlapping gravitational-wave signals and non-stationary noise artifacts* | ✓ |
| [arXiv:2509.13842](https://arxiv.org/abs/2509.13842) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2509.13842_V%C3%ADlchez2025_Simulation_based_Inference_of_Massive_Black_Hole_Binaries_using_Sequen.pdf) | Martín Vílchez & Sopuerta (2025), *Simulation-based Inference of Massive Black Hole Binaries using Sequential Neural Likelihood* | ✓ |
| [arXiv:2603.20431](https://arxiv.org/abs/2603.20431) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2603.20431_Spadaro2026_Accurate_and_efficient_simulation_based_inference_for_massive_black_ho.pdf) | Spadaro et al. (2026), *Accurate and efficient simulation-based inference for massive black-hole binaries with LISA* | ✓ |
| [arXiv:2604.04957](https://arxiv.org/abs/2604.04957) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2604.04957_Liang2026_FluxMC_Rapid_and_High_Fidelity_Inference_for_Space_Based_Gravitational.pdf) | Liang et al. (2026), *FluxMC: Rapid and High-Fidelity Inference for Space-Based Gravitational-Wave Observations* | ✓ |
| [arXiv:2604.13867](https://arxiv.org/abs/2604.13867) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2604.13867_Sun2026_Robust_parameter_inference_for_Taiji_via_time_frequency_contrastive_le.pdf) | Sun et al. (2026), *Robust parameter inference for Taiji via time-frequency contrastive learning and normalizing flows* | ✓ |
| [arXiv:2604.24330](https://arxiv.org/abs/2604.24330) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2604.24330_Zhang2026_Pre_localization_of_Massive_Black_Hole_Binaries_in_the_Millihertz_Band.pdf) | Zhang et al. (2026), *Pre-localization of Massive Black Hole Binaries in the Millihertz Band* | ✓ |
| [arXiv:2610.39980](https://arxiv.org/abs/2610.39980) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2610.39980_Isfan2026_Benchmarking_Quantum_Neural_Networks_Developed_for_MBHB_Coalescence_in.pdf) | Isfan et al. (2026), *Benchmarking Quantum Neural Networks Developed for MBHB Coalescence in the Context of LISA Space Mission* | ✓ |
| [arXiv:2611.26411](https://arxiv.org/abs/2611.26411) · [PDF](reference/paper_about_MBHB/03_machine_learning_and_SBI/2611.26411_Srinivasan2026_Low_Latency_Alerts_of_Massive_Black_Hole_Binaries_in_LISA.pdf) | Srinivasan et al. (2026), *Low-Latency Alerts of Massive Black Hole Binaries in LISA* | ✓ |
