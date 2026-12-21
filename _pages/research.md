---
permalink: /research/
title: ""
author_profile: true
redirect_from: 
  - /research.html
---

<style>
.paper-list { margin: 0.2em 0 1.2em; }
.paper-list details { border-bottom: 1px solid #ececec; }
.paper-list details:first-of-type { border-top: 1px solid #ececec; }
.paper-list summary {
  cursor: pointer;
  list-style: none;
  position: relative;
  padding: 0.3em 0.4em 0.3em 1.5em;
  line-height: 1.4;
  font-size: 0.95em;
  transition: background 0.15s ease;
}
.paper-list summary::-webkit-details-marker { display: none; }
.paper-list summary::before {
  content: "\25B8";
  position: absolute;
  left: 0.35em;
  top: 0.34em;
  color: #b0b0b0;
  transition: transform 0.2s ease;
}
.paper-list details[open] > summary::before { transform: rotate(90deg); }
.paper-list summary:hover { background: #f7f7f7; }
.paper-list summary:focus-visible { outline: 2px solid #5b9dd9; outline-offset: 2px; }
.paper-list .reveal { margin: 0.05em 0 0.5em 1.5em; }
.paper-list details[open] > .reveal { animation: rollDown 0.25s ease; }
@keyframes rollDown {
  from { opacity: 0; transform: translateY(-5px); }
  to   { opacity: 1; transform: translateY(0); }
}
.paper-list .reveal .abstract {
  margin: 0;
  padding: 0.05em 1em 0.05em 1em;
  border-left: 3px solid #e2e2e2;
  color: #555;
  font-size: 0.88em;
  line-height: 1.5;
}
.paper-list .reveal .abstract p { margin: 0 0 0.45em; }
.paper-list .reveal .abstract p:last-child { margin: 0; }
.paper-list .reveal .impl {
  margin: 0.55em 0 0;
  padding-left: 1.3em;
  font-size: 0.9em;
  color: #555;
}
.paper-list .reveal .impl li { margin: 0.15em 0; }
.paper-list .no-abstract { color: #999; font-style: italic; }
details.section-roll { margin-bottom: 1.5em; }
details.section-roll > summary { list-style: none; cursor: pointer; }
details.section-roll > summary::-webkit-details-marker { display: none; }
details.section-roll > summary > h1::after {
  content: "\25B8";
  display: inline-block;
  margin-left: 0.4em;
  color: #b0b0b0;
  font-size: 0.8em;
  transition: transform 0.2s ease;
}
details.section-roll[open] > summary > h1::after { transform: rotate(90deg); }
details.section-roll > summary:hover > h1 { color: #555; }
details.section-roll[open] > .paper-list { animation: rollDown 0.25s ease; }
.text-gray {
    color: #555;
  }
</style>

Working Papers
======

<div class="paper-list">
<details>
<summary>Testing Identification in Mediation and Dynamic Treatment Models (with <a href="https://www.unifr.ch/appecon/en/team/martin-huber/">Martin Huber</a> and <a href="https://kevinkloiber.github.io">Kevin Kloiber</a>,<a href="https://arxiv.org/abs/2406.13826">arXiv:2406.13826</a>, <a href="https://lukaslaffers.github.io/files/presentation_LL_StG.pdf">slides</a>)</summary>
<div class="reveal">
<div class="abstract"><p>We propose a test for the identification of causal effects in mediation and dynamic treatment models that is based on two sets of observed variables, namely covariates to be controlled for and suspected instruments, building on the test by Huber and Kueck (2022) for single treatment models. We consider models with a sequential assignment of a treatment and a mediator to assess the direct treatment effect (net of the mediator), the indirect treatment effect (via the mediator), or the joint effect of both treatment and mediator. We establish testable conditions for identifying such effects in observational data. These conditions jointly imply (1) the exogeneity of the treatment and the mediator conditional on covariates and (2) the validity of distinct instruments for the treatment and the mediator, meaning that the instruments do not directly affect the outcome (other than through the treatment or mediator) and are unconfounded given the covariates. Our framework extends to post-treatment sample selection or attrition problems when replacing the mediator by a selection indicator for observing the outcome, enabling joint testing of the selectivity of treatment and attrition. We propose a machine learning-based test to control for covariates in a data-driven manner and analyze its finite sample performance in a simulation study. Additionally, we apply our method to Slovak labor market data and find that our testable implications are not rejected for a sequence of training programs typically considered in dynamic treatment evaluations.</p></div>
<ul class="impl"><li>R &mdash; <a href="https://cran.r-project.org/web/packages/causalweight/index.html"><code>testmedident</code> in causalweight</a> package</li></ul>
</div>
</details>
<details>
<summary>Testing Full Mediation of Treatment Effects and the Identifiability of Causal Mechanisms (with <a href="https://www.unifr.ch/appecon/en/team/martin-huber/">Martin Huber</a> and <a href="https://kevinkloiber.github.io">Kevin Kloiber</a>, <a href="https://arxiv.org/abs/2603.04109">arXiv:2603.04109</a>, <a href="https://lukaslaffers.github.io/files/Laffers_UNIL.pdf">slides</a>)</summary>
<div class="reveal">
<div class="abstract"><p>In causal analysis, understanding the causal mechanisms through which an intervention or treatment affects an outcome is often of central interest. We propose a test to evaluate (i) whether the causal effect of a treatment that is randomly assigned conditional on covariates is fully mediated by, or operates exclusively through, observed intermediate outcomes (referred to as mediators or surrogate outcomes), and (ii) whether the various causal mechanisms operating through different mediators are identifiable conditional on covariates. We demonstrate that if both full mediation and identification of causal mechanisms hold, then the conditionally random treatment is conditionally independent of the outcome given the mediators and covariates. Furthermore, we extend our framework to settings with non-randomly assigned treatments. We show that, in this case, full mediation remains testable, while identification of causal mechanisms is no longer guaranteed. We propose a double machine learning framework for implementing the test that can incorporate high-dimensional covariates and is root-n consistent and asymptotically normal under specific regularity conditions. We also present a simulation study demonstrating good finite-sample performance of our method, along with two empirical applications revisiting randomized experiments on maternal mental health and social norms.</p></div>
</div>
</details>
<details>
<summary>Mothers' Job Search after Childbirth and Earnings (with <a href="https://sites.google.com/site/bernhardecon/">Bernhard Schmidpeter</a>,<a><strong> revise and resubmit</strong></a>, <a href="https://lukaslaffers.github.io/files/Mothers_May2025.pdf">May 2025</a>, <a href="https://lukaslaffers.github.io/files/mothers_presentation.pdf">slides</a>)</summary>
<div class="reveal">
<div class="abstract">This paper studies whether and how job mobility after childbirth affects mothers' careers and reduces the "motherhood penalty." Using administrative data, we show high job mobility among mothers post-childbirth. Employing a partial identification approach, we find that mothers who change jobs earn more both immediately at re-employment and up to 15 years later, narrowing the earnings gap with their partners. These benefits are mostly concentrated among higher-earning mothers. Increased childcare support from partners and moves to faster-growing firms drive these positive impacts, even if this requires longer commutes. However, high mobility costs limit more mothers from reaching better job opportunities.</div>
</div>
</details>
<details>
<summary>Locking-in or Pushing-out: The Caseworker Dilemma (with <a href="https://ekonom.sav.sk/sk/pracovnici/zuzana-kostalova">Zuzana Koštálová</a> and <a href="http://ekonom.sav.sk/sk/pracovnici/miroslav-stefanik">Miroslav Štefánik</a>, <a href="https://ekonom.sav.sk/uploads/journals/438_wp115-stefanik-zmena-na_web.pdf">IER WP</a>, <a href="https://lukaslaffers.github.io/files/DML_presentation-3.pdf">slides</a>)</summary>
<div class="reveal">
<div class="abstract">Using rich administrative data on job seekers registered with the Slovak public employment service, we employ a dynamic estimation approach based on double machine learning to describe a country's implementation of the Youth Guarantee initiative through employment policy programs. The spectrum of the programs considered ranges from classroom training through hiring incentives and subsidized employment in the private sector to public works organized at the municipality level. We estimate the impact of participation in the specific sequences of programs on the absence of individuals from registered unemployment after three and four years. Our case study offers comparative evidence that affirms the conclusions of active labour market policy impact evaluation meta-analyses. Our results confirm that the impact of these programs is greater: i) if applied earlier in the unemployment period, ii) for workplace experience in the private sector and iii) if various types of programmes are combined.
Furthermore, to facilitate caseworker decision-making, we quantify the impact of the evaluated programs on more or less employable job seekers, thus documenting the advanced data-mining functionality of a recently developed machine-learning estimator applied in an information-rich data context.</div>
</div>
</details>
<details>
<summary>Afraid of Automation? Choose your Training Carefully (with <a href="https://ekonom.sav.sk/sk/pracovnici/zuzana-kostalova">Zuzana Koštálová</a>, <a href="http://ekonom.sav.sk/sk/pracovnici/miroslav-stefanik">Miroslav Štefánik</a>, <a href="https://ekonom.sav.sk/uploads/journals/437_wp_116-kostalova-final_fin_na_web.pdf">IER WP</a>)</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract">The training programmes provided within the active labour market policy (ALMP), if effective, could support individuals in their career transition and help them tackle challenges imposed by automation.
This paper explores a training programme provided to job seekers in Slovakia, the OECD country with the highest average risk of automation. The scheme allows job seekers to choose their training specialisation. 

Applying double machine learning to estimate the average treatment effect of training participation under the unconfoundedness assumption, we evaluate the most popular, gender-divided training specialisations chosen by job seekers. 

Female participants prefer specialisations targeting occupations with a lower automation risk than men. Training participation also reduces the risk of automation of male participants, but mainly because they were faced with a higher risk of automation in their previous occupations. 

Our data allow us to observe different outcomes of interest, drawing differential insights on particular training specialisations. While some training specialisations are used as a means to find employment abroad or to enter the informal sector. Other training specialisations provide opportunities for low-skilled job seekers to obtain within-country employment in occupations with a lower risk of automation. Our findings reveal that the most effective training specialisations do not necessarily overlap with those that are most effective in reducing the risk of automation. Our findings have relevance for designing the job-seeker-selected, publicly funded training schemes. </div>
</div>
</details>
<details>
<summary>Causal Mechanisms of Relative Age Effects on Adolescent Risky Behaviours (with <a href="https://sites.google.com/site/lucafumarco/home">Luca Fumarco</a> and <a href="https://sites.google.com/view/principefrancesco/">Francesco Principe</a>, <a href="https://www.york.ac.uk/economics/hedg/wps/wp2026/">HEDG WP 26/01</a>)</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract">Age differences between classmates have gained attention in research and policy, yet underlying mechanisms remain understudied. We examine how relative age affects adolescents’ risky behaviors across Europe. Using Health Behaviour in School-Aged Children data and a two-stage least squares strategy, we identify causal relative-age effects net of absolute age and season-of-birth confounders. Relatively younger students are more likely to engage in substance use. Causal mediation analysis shows that academic self-concept, well-being, self-esteem, and peer support amplify these effects, while sexual and aggressive behaviors are driven by maturity differences. Evidence from additional data suggests younger students perceive greater prevalence of use.</div>
</div>
</details>
<details>
<summary>Identification of the average treatment effect when SUTVA is violated (with <a href="https://sites.google.com/site/giovannimellace/">Giovanni Mellace</a>, <a href="https://www.sdu.dk/-/media/files/om_sdu/institutter/ivoe/disc_papers/disc_2020/dpbe3_2020.pdf">SDU discussion paper 3/2020</a>)</summary>
<div class="reveal">
<div class="abstract"><p>The stable unit treatment value assumption (SUTVA) ensures that only two
potential outcomes exist and that one of them is observed for each individual.
After providing new insights on SUTVA validity, we derive sharp bounds on the
average treatment effect (ATE) of a binary treatment on a binary outcome as a
function of the share of units, α, for which SUTVA is potentially violated. Then we
show how to compute the maximum value of α such that the sign of the ATE is still
identified. After decomposing SUTVA into two separate assumptions, we provide
weaker conditions that might help sharpening our bounds. Furthermore, we show
how some of our results can be extended to continuous outcomes. Finally, we
estimate our bounds in two well known experiments, the U.S. Job Corps training
program and the Colombian PACES vouchers for private schooling.</p></div>
</div>
</details>
</div>

Work in Progress
======

<div class="paper-list">

<details>
<summary>Changing Gaps, Stable Odds: Parental Education and Ability during Educational Expansion (with <a href="https://sites.google.com/site/alinebuetikofer/home">Aline Bütikofer</a> and <a href="https://sites.google.com/view/kjellsalvanes/home">Kjell Salvanes</a>)</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract"><p class="no-abstract">Abstract coming soon.</p></div>
</div>
</details>
<details>
<summary>Quantile Regression Coefficients for Individual Treatment Effects (with <a href="https://jurajbodik.com">Juraj Bodik</a>)</summary>
<div class="reveal">
<div class="abstract"><p class="no-abstract">Abstract coming soon.</p></div>
</div>
</details>

<details>
<summary>A salary attractive enough (with <a href="https://ekonom.sav.sk/sk/pracovnici/zuzana-kostalova">Zuzana Koštálová</a>, <a href="https://www.econ.muni.cz/en/about-us/staff/239522-stefan-lyocsa">Štefan Lyócsa</a> and <a href="http://ekonom.sav.sk/sk/pracovnici/miroslav-stefanik">Miroslav Štefánik</a>)</summary>
<div class="reveal">
<div class="abstract"><p>Job-search theory predicts that a higher posted wage attracts more applicants and speeds up hiring, yet empirical evidence on these associations is mixed. We use 119,425 online job advertisements from the dominant Slovak job portal in 2022, grouped into 106 occupational labour-market segments, which record the offered wage, the vacancy's attractiveness (views and reactions) and its duration (early closing, reposting and time online) separately. We measure the wage as a premium relative to comparable advertisements in the same market, predicted out-of-sample with machine-learning models, and estimate its association with each outcome, and the heterogeneity of this association, with a causal forest and a market-level slope regression, weighting for non-random wage disclosure. A higher wage premium is clearly associated with higher attractiveness, and the strength of this association differs both between occupational markets, being weaker in higher-paying markets, and between advertisements within a market. The association with duration is weaker: a premium goes with less reposting, while its association with early closing and time online is small. The heterogeneity of this association lies almost entirely between individual advertisements (recruitment urgency, employer size, graduate eligibility) rather than between occupations. This pattern is consistent with theoretical concepts of directed job search for attractiveness and with firm-level recruiting-intensity and hiring-standards decisions for duration.</p></div>
</div>
</details>

<details>
<summary>Testing Instrument Validity in Peer-Effects Models (with <a href="https://www.unifr.ch/appecon/en/team/martin-huber/">Martin Huber</a>, <a href="https://www.dice.hhu.de/en/dice/people/professors-1/kueck">Jannis Kueck</a> and <a href="https://www.statec.hhu.de/unser-team/anna-schmidt-bsc">Anna Schmidt</a>)</summary>
<div class="reveal">
<div class="abstract"><p class="no-abstract">Abstract coming soon.</p></div>
</div>
</details>

</div>

<!--
<details>
<summary>Identification by exhaustive DAG search (with Martin Huber)</summary>
<div class="reveal">
<div class="abstract"><p class="no-abstract">Abstract coming soon.</p></div>
</div>
</details>
<details>
<summary>QUAIDS estimation with non-negativity constraints (with Fred Schroyen)</summary>
<div class="reveal">
<div class="abstract"><p class="no-abstract">Abstract coming soon.</p></div>
</div>
<details>
<summary>Wage premium in occupational labour markets (with Zuzana Kostalova, Stefan Lyocsa and Miroslav Stefanik)</summary>
<div class="reveal">
<div class="abstract"><p class="no-abstract">Abstract coming soon.</p></div>
</div>
</details>-->




Publications
======

<div class="paper-list">
<details>
<summary>Correcting for Nonignorable Nonresponse Bias in Ordinal Observational Survey Data (with <a href="https://jozefmichalmintal.com">Jozef Michal Mintal</a> and Ivan Sutoris, <a href="https://doi.org/10.1017/pan.2026.10055"><strong><em>Political Analysis</em></strong>, 2026, online first</a>, WP: <a href="https://arxiv.org/abs/2602.07704">arXiv:2602.07704</a>, <a href="https://lukaslaffers.github.io/files/presentation_LL_SEAM.pdf">slides</a>)</summary>
<div class="reveal">
<div class="abstract"><p>Many political surveys rely on post-stratification, raking, or related weighting adjustments to align
respondents with the target population. But when respondents differ from nonrespondents on the outcome
itself (nonignorable nonresponse), these adjustments can fail, introducing bias even into basic descriptives.
We provide a practical method that corrects for nonignorable nonresponse by leveraging response-
propensity proxies (e.g., a respondent’s rating of the interview, or interviewer-coded cooperativeness)
observed among respondents to extrapolate toward nonrespondents, while directly integrating observable
covariates and retaining the benefits of post-stratification with known population shares. The method
generalizes the variable-response-propensity (VRP) framework of Peress (2010) from binary to ordinal
outcomes, which are widely used to measure trust, satisfaction, and policy attitudes. The resulting estimator
is computed by maximum likelihood and implemented in a compact R routine that handles both ordinal
and binary outcomes. Using the 2024 American National Election Study (ANES), we show that accounting
for nonignorable nonresponse produces substantively meaningful shifts for life satisfaction (estimated
latent correlation ρ ≈ 0.47), while yielding only modest changes for retrospective economic evaluations
(ρ ≈ 0.14), highlighting when nonignorable nonresponse substantively affects survey estimates.</p></div>
<ul class="impl"><li>R &mdash; <a href="https://github.com/LukasLaffers/vrpoprob"><code>vrpoprob</code></a></li></ul>
</div>
</details>
<details>
<summary>Sensitivity of Bounds on ATEs under Survey Non-response (with Roman Nedela, <a href="https://www.sciencedirect.com/science/article/abs/pii/S2452306222000053"><strong><em>Econometrics and Statistics</em></strong>, 2025, 34, 1&ndash;13</a>)</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract">The problem of bounding average treatment effects under survey nonresponse, when data collection entails sequential efforts made to obtain response, can be formulated as an optimization problem. It is shown that this formulation is equivalent to the original problem and further extends it into a sensitivity analysis of the identifying assumptions. Departure from the assumption of treatment exogeneity can be controlled via an interpretable parameter and thus allows to quantify the importance of the crucial identification assumption.</div>
</div>
</details>
<details>
<summary>Supporting the right workplace experience: A dynamic evaluation of three activation programmes for young job seekers in Slovakia (with <a href="http://ekonom.sav.sk/sk/pracovnici/miroslav-stefanik">Miroslav Štefánik</a>, <a href="https://link.springer.com/article/10.1186/s12651-024-00374-x"><strong><em>Journal for Labour Market Research</em></strong>, 2024, 58, 16</a>)</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract">This paper investigates three alternative active labour market policy programmes available to young job seekers in Slovakia who were registered in 2011. All of the programmes facilitate gaining work experience and share a comparable design; however, they differ mainly in the collected workplace experience and the composition of participants. Using administrative data, we first explore the selection into each programme; second, we estimate the treatment effects on job seekers’ postparticipation absence from the registry of the unemployed. For this we argue that we have sufficiently rich data to control for selection into programs. We use a dynamic estimator and report the average treatment effects of participation in different periods between the sixth and fifteenth month after starting unemployment. For participation in earlier stages of unemployment, we confirm differences in the programmes impacts, with patterns described by previous literature; workplace experience collected in either the private sector or in a regular workplace appears to improve the chances of absence from registered unemployment of young job seekers relatively more than does participation in a public works type of programme. When compared later in the unemployment spell, the between-programme differences level out. Despite its ambivalent average impact, the public works type of programme positively impacts specific subgroups of participants.</div>
</div>
</details>
<details>
<summary>Double machine learning for sample selection models (with <a href="https://liser.elsevierpure.com/en/persons/michela-bia">Michela Bia</a> and <a href="https://www.unifr.ch/appecon/en/team/martin-huber/">Martin Huber</a>, <a href="https://www.tandfonline.com/doi/full/10.1080/07350015.2023.2271071"><strong><em>Journal of Business &amp; Economic Statistics</em></strong>, 2024, 42 (3), 958&ndash;969</a>, previous WP <a href="https://arxiv.org/abs/2012.00745">arXiv:2012.00745</a>, presentation: <a href="https://www.youtube.com/watch?list=PL-MRd_-k_6x1dYwWftAAxg-f4B3jbmfbT&amp;v=wp6avQodTtk">UCL</a> by MH)</summary>
<div class="reveal">
<div class="abstract"><p>This paper considers the evaluation of discretely distributed treatments when outcomes are only observed for a subpopulation due to sample selection or outcome attrition. For identification, we combine a selection-on-observables assumption for treatment assignment with either selection-on-observables or instrumental variable assumptions concerning the outcome attrition/sample selection process. We also consider dynamic confounding, meaning that covariates that jointly affect sample selection and the outcome may (at least partly) be influenced by the treatment. To control in a data-driven way for a potentially high dimensional set of pre- and/or post-treatment covariates, we adapt the double machine learning framework for treatment evaluation to sample selection problems. We make use of (a) Neyman-orthogonal, doubly robust, and efficient score functions, which imply the robustness of treatment effect estimation to moderate regularization biases in the machine learning-based estimation of the outcome, treatment, or sample selection models and (b) sample splitting (or cross-fitting) to prevent overfitting bias. We demonstrate that the proposed estimators are asymptotically normal and root-n consistent under specific regularity conditions concerning the machine learners and investigate their finite sample properties in a simulation study. We also apply our proposed methodology to the Job Corps data for evaluating the effect of training on hourly wages which are only observed conditional on employment. The estimator is available in the causalweight package for the statistical software R.</p></div>
<ul class="impl"><li>R &mdash; <a href="https://cran.r-project.org/web/packages/causalweight/index.html"><code>treatselDML</code> in causalweight</a> package</li><li>R &mdash; <a href="https://cran.r-project.org/web/packages/DoubleML/index.html"><code>DoubleMLSSM</code> in DoubleML</a> package by Petronela Jasenáková</li><li>Python &mdash; <a href="https://docs.doubleml.org/stable/guide/models.html#sample-selection-models-ssm"><code>DoubleMLSSM</code> in DoubleML</a> by <a href="https://www.linkedin.com/in/mychaela98/">Michaela Kecskésová</a></li></ul>
</div>
</details>
<details>
<summary>Bounds on direct and indirect effects under treatment/mediator endogeneity and outcome attrition (with <a href="https://www.unifr.ch/appecon/en/team/martin-huber/">Martin Huber</a>, <a href="https://www.tandfonline.com/doi/full/10.1080/07474938.2022.2127077"><strong><em>Econometric Reviews</em></strong>, 2022, 41 (10), 1141&ndash;1163</a>, previous WP <a href="https://arxiv.org/abs/2002.05253">arXiv:2002.05253</a>, presentation: <a href="https://youtu.be/BhQcDF3Tds0?list=PL-MRd_-k_6x1dYwWftAAxg-f4B3jbmfbT&amp;t=2960">EEA 2020</a>)</summary>
<div class="reveal">
<div class="abstract"><p>Causal mediation analysis aims at disentangling a treatment effect into an indirect mechanism operating through an intermediate outcome or mediator, as well as the direct effect of the treatment on the outcome of interest. However, the evaluation of direct and indirect effects is frequently complicated by non-ignorable selection into the treatment and/or mediator, even after controlling for observables, as well as sample selection/outcome attrition. We propose a method for bounding direct and indirect effects in the presence of such complications using a method that is based on a sequence of linear programming problems. Considering inverse probability weighting by propensity scores, we compute the weights that would yield identification in the absence of complications and perturb them by an entropy parameter reflecting a specific amount of propensity score misspecification to set-identify the effects of interest. We apply our method to data from the National Longitudinal Survey of Youth 1979 to derive bounds on the explained and unexplained components of a gender wage gap decomposition that is likely prone to non-ignorable mediator selection and outcome attrition.</p></div>
</div>
</details>
<details>
<summary>Evaluating (weighted) dynamic treatment effects by double machine learning (with <a href="https://sites.google.com/site/hugobodoryofficial/">Hugo Bodory</a> and <a href="https://www.unifr.ch/appecon/en/team/martin-huber/">Martin Huber</a>, <a href="https://academic.oup.com/ectj/article/25/3/628/6604379?guestAccessKey=87434a14-b55f-4fc9-8570-93cdb9577f2f"><strong><em>Econometrics Journal</em></strong>, 2022, 25 (3), 628&ndash;648</a>)</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract">We consider evaluating the causal effects of dynamic treatments, i.e., of mul-tiple treatment sequences in various periods, based on double machine learning to control for observed, time-varying covariates in a data-driven way under a selection-on-observables assumption. To this end, we make use of so-called Neyman-orthogonal score functions, which imply the robustness of treatment effect estimation to moderate (local) misspecifications of the dynamic outcome and treatment models. This robustness property permits approximating outcome and treatment models by double machine learning even under high-dimensional covariates. In addition to effect estimation for the total population, we consider weighted estimation that permits assessing dynamic treatment effects in specific subgroups, e.g., among those treated in the first treatment period. We demonstrate that the estimators are asymptotically normal and root-n-consistent under specific regularity conditions and investigate their finite sample properties in a simulation study. Finally, we apply the methods to the Job Corps study.</div>
<ul class="impl"><li>R &mdash; <a href="https://cran.r-project.org/web/packages/causalweight/index.html"><code>dyntreatDML</code> in causalweight</a> package</li></ul>
</div>
</details>
<details>
<summary>Causal mediation analysis with double machine learning (with <a href="http://www.farbmacher.de">Helmut Farbmacher</a>, <a href="https://www.unifr.ch/appecon/en/team/martin-huber/">Martin Huber</a>, <a href="https://www3.unifr.ch/appecon/en/chair/team/henrika-langen.html">Henrika Langen</a> and <a href="https://sites.google.com/site/spindlermartin/">Martin Spindler</a>, <a href="https://academic.oup.com/ectj/advance-article/doi/10.1093/ectj/utac003/6517682?guestAccessKey=bee35ef3-9be1-4944-adeb-8915458c01cf"><strong><em>Econometrics Journal</em></strong>, 2022, 25 (2), 277&ndash;300</a>, <a href="https://academic.oup.com/ectj/pages/editors-choice"><em>May 2022 Editor's choice article</em></a>, presentations: <a href="https://www.youtube.com/watch?list=PL-MRd_-k_6x1dYwWftAAxg-f4B3jbmfbT&amp;v=tuBXi3zCCHY">MonashU</a>, <a href="https://youtu.be/__P5DP0WQpo?list=PL-MRd_-k_6x1dYwWftAAxg-f4B3jbmfbT&amp;t=3701">ESWC 2020</a> by MH, among top 1% highly cited WoS papers in Economics &amp; Business)</summary>
<div class="reveal">
<div class="abstract"><p>This paper combines causal mediation analysis with double machine learning for a data-driven control of observed confounders in a high-dimensional setting. The average indirect effect of a binary treatment and the unmediated direct effect are estimated based on efficient score functions, which are robust with respect to misspecifications of the outcome, mediator, and treatment models. This property is key for selecting these models by double machine learning, which is combined with data splitting to prevent overfitting. We demonstrate that the effect estimators are asymptotically normal and <em>n</em><sup>&minus;1/2</sup>-consistent under specific regularity conditions and investigate the finite sample properties of the suggested methods in a simulation study when considering lasso as machine learner. We also provide an empirical application to the US National Longitudinal Survey of Youth, assessing the indirect effect of health insurance coverage on general health operating via routine checkups as mediator, as well as the direct effect.</p></div>
<ul class="impl"><li>R &mdash; <a href="https://cran.r-project.org/web/packages/causalweight/index.html"><code>medDML</code> in causalweight</a> package</li></ul>
</div>
</details>
<details>
<summary>The Impact of Repeated Mass Antigen Testing for COVID-19 on the Prevalence of the Disease (with <a href="https://people.ceu.edu/martin_kahanec">Martin Kahanec</a> and <a href="https://sites.google.com/site/bernhardecon/">Bernhard Schmidpeter</a>, <a href="https://link.springer.com/article/10.1007/s00148-021-00856-z"><strong><em>Journal of Population Economics</em></strong>, 2021, 34 (4), 1105&ndash;1140</a>, media coverage: <a href="https://dennikn.sk/2260303/ekonom-kahanec-plosne-antigenove-testovanie-spomaluje-pandemiu-efekt-sa-vytraca-po-zhruba-dvoch-tyzdnoch/">Denník N</a>)</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract">In the absence of effective vaccination, mass testing and quarantining of positive cases and their contacts could help to mitigate pandemics and allow economies to stay open. We investigate the effects of repeated mass testing on the COVID-19 pandemic caused by the SARS-CoV-2 virus, using data from the first ever nationwide rapid antigen testing implemented in Slovakia in autumn 2020. After the first round of testing, only districts above an ex ante unknown threshold of test positivity were re-tested. Comparing districts above and below the threshold, we provide evidence that repeated mass antigen testing can temporarily reduce the number of new infections. Our results suggest that mass testing coupled with the quarantining of positive cases and their contacts could be an effective tool in mitigating pandemics. For lasting effects, re-testing at regular intervals would likely be necessary.</div>
</div>
</details>
<details>
<summary>Early Child Development and Parents' Labor Supply (with <a href="https://sites.google.com/site/bernhardecon/">Bernhard Schmidpeter</a>, <a href="https://onlinelibrary.wiley.com/doi/abs/10.1002/jae.2803"><strong><em>Journal of Applied Econometrics</em></strong>, 2021, 36 (2), 190&ndash;208</a>, <a href="http://ftp.iza.org/dp13531.pdf">IZA discussion paper 13531</a>)</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract">The impact of children's early development status on parental labor market outcomes is not well established in the empirical literature. We combine an instrumental variable approach to account for the endogeneity of the development status with a model of nonrandom labor force participation to identify its impact. A one-unit increase in our poor child development index reduces long-term maternal weekly hours worked by 9 h and weekly income by A$215. We provide evidence that mothers substitute working time with childcare to compensate for early disadvantages. We do not find any responses of fathers to early child development.</div>
</div>
</details>
<details>
<summary>Bounding Average Treatment Effects using Linear Programming (<a href="https://link.springer.com/article/10.1007/s00181-018-1474-z"><strong><em>Empirical Economics</em></strong>, 2019, 57 (3), 727&ndash;767</a>, <a href="https://rdcu.be/S6cw">view-only link</a>, based on chapter 3 <a href="https://lukaslaffers.github.io/files/Dissertation+Laffers.pdf">here</a>, previous version <a href="https://www.econstor.eu/bitstream/10419/130074/1/839462700.pdf">Cemmap CWP70/15</a>, <a href="https://lukaslaffers.github.io/files/ttr0z3eaif8y3tq4dresfxsl3bhqe4">MATLAB code</a>)</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract">This paper presents a method of calculating sharp bounds on the average treatment effect using linear programming under identifying assumptions commonly used in the literature. This new method provides a sensitivity analysis of the identifying assumptions and missing data in two applications. The first application looks at the effect of parents’ schooling on children’s schooling, and the second application studies the effect of mandatory arrest policy on domestic violence recidivism. This paper shows that even a mild departure from identifying assumptions may substantially widen the bounds on average treatment effects. Allowing for a small fraction of the data to be missing also has a large impact on the results.</div>
</div>
</details>
<details>
<summary>Identification in Models with Discrete Variables (<a href="https://link.springer.com/article/10.1007/s10614-017-9758-5"><strong><em>Computational Economics</em></strong>, 2019, 53 (2), 657&ndash;696</a>, <a href="https://rdcu.be/wv2N">view-only link</a>, based on chapter 1 <a href="https://lukaslaffers.github.io/files/Dissertation+Laffers.pdf">here</a>, previous version <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2205827">NHH discussion paper 01/2013</a>)</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract">This paper provides a novel, simple, and computationally tractable method for determining an identified set that can account for a broad set of economic models when the economic variables are discrete. Using this method, we show using a simple example how imperfect instruments affect the size of the identified set when the assumption of strict exogeneity is relaxed. This knowledge can be of great value, as it is interesting to know the extent to which the exogeneity assumption drives results, given it is often a matter of some controversy. Moreover, the flexibility obtained from our newly proposed method suggests that the determination of the identified set need no longer be application specific, with the analysis presenting a unifying framework that algorithmically approaches the question of identification.</div>
</div>
</details>
<details>
<summary>Sharp IV Bounds on Average Treatment Effects on the Treated and other Populations under Endogeneity and Noncompliance (with <a href="https://www.unifr.ch/appecon/en/team/martin-huber/">Martin Huber</a> and <a href="https://sites.google.com/site/giovannimellace/">Giovanni Mellace</a>, <a href="https://onlinelibrary.wiley.com/doi/10.1002/jae.2473/full"><strong><em>Journal of Applied Econometrics</em></strong>, 2017, 32 (1), 56&ndash;79</a>, <a href="https://www.alexandria.unisg.ch/export/DL/239581.pdf">appendix</a>, <a href="http://qed.econ.queensu.ca/jae/forthcoming/huber-mellace-laffers/">MATLAB code</a>, "Economicus" prize awarded (VÚB foundation))</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract">In the presence of an endogenous binary treatment and a valid binary instrument, causal effects are point identified only for the subpopulation of compliers, given that the treatment is monotone in the instrument. With the exception of the entire population, causal inference for further subpopulations has been widely ignored in econometrics. We invoke treatment monotonicity and/or dominance assumptions to derive sharp bounds on the average treatment effects on the treated, as well as on other groups. Furthermore, we use our methods to assess the educational impact of a school voucher program in Colombia and discuss testable implications of our assumptions. </div>
</div>
</details>
<details>
<summary>Sensitivity of the Bounds on the ATE in the Presence of Sample Selection (with Roman Nedela, <a href="https://www.sciencedirect.com/science/article/pii/S0165176517302665"><strong><em>Economics Letters</em></strong>, 2017, 158, 84&ndash;87</a>, <a href="https://lukaslaffers.github.io/files/supplementary_files.zip">MATLAB code</a>)</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract">This paper reformulates the problem of bounding average treatment effects under sample selection studied in Lee (2009) as an optimization problem. This allows researchers to easily conduct sensitivity analyses of the identifying assumptions while the bounds remain sharp. We provide a mathematical formulation of the problem, replicate the existing analytical results and extend them to a sensitivity analysis.</div>
</div>
</details>
<details>
<summary>A Note on Testing Instrument Validity for the Identification of LATE (with <a href="https://sites.google.com/site/giovannimellace/">Giovanni Mellace</a>, <a href="https://link.springer.com/article/10.1007/s00181-016-1148-7"><strong><em>Empirical Economics</em></strong>, 2017, 53 (3), 1281&ndash;1286</a>, <a href="https://rdcu.be/vbfY">view-only link</a>, WP version: <a href="http://www.sdu.dk/~/media/Files/Om_SDU/Institutter/Ivoe/Disc_papers/Disc_2015/dpbe4_2015.pdf">pdf</a>)</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract">In this paper, we show that the testable implications derived in Huber and Mellace (Rev Econ Stat 97:398, 2015) are the best possible to detect invalid instruments in the presence of heterogeneous treatment effects and endogeneity. We also provide formal proof of the fact that those testable implications are only necessary, but not sufficient, conditions for instrument validity.</div>
</div>
</details>
<details>
<summary>A Note on Bounding Average Treatment Effects (<a href="https://doi.org/10.1016/j.econlet.2013.05.029"><strong><em>Economics Letters</em></strong>, 2013, 120 (3), 424&ndash;428</a>, <a href="https://lukaslaffers.github.io/files/Bounds.zip">MATLAB code</a>)</summary>
<div class="reveal">
<!-- TODO: add abstract -->
<div class="abstract">Imposing the monotone treatment selection (MTS) assumption and the monotone instrumental variable (MIV) assumption implies bounds on average treatment effect that differ from those commonly reported in the applied literature. Instead, for the bounds to be correct, we should use an MTS assumption conditional on the value of a monotone instrument (cMTS). In this paper, we present an empirical example of bounding the effect of the mother’s education on her children’s education, in which the MTS and cMTS assumptions lead to considerably different bounds on the treatment effects.</div>
</div>
</details>
</div>

Research Interests
======

- Econometrics
- Partial Identification
- Causal Inference
- Labor Economics

<details class="section-roll">
<summary><h1 id="publications-other-fields">Selected publications in other fields</h1></summary>
<div class="paper-list">
<details>
<summary>Phosphatidylethanol in ACLD: The Role of Transfer and Anemia (with Ľubomír Skladaný et al., <a href="https://doi.org/10.1016/j.jhepr.2026.102123"><strong><em>JHEP Reports</em></strong>, 2026, 102123</a>)</summary>
<div class="reveal">
<div class="abstract"><p><strong>Background &amp; Aims:</strong> Alcohol use is often underreported in advanced chronic liver disease (ACLD). Phosphatidylethanol (PEth), a direct blood marker of recent drinking, has been validated mainly in outpatients. We assessed the association between PEth and the Alcohol Use Disorders Identification Test (AUDIT) in hospitalized patients with ACLD, and whether interhospital transfer or anemia modifies it.</p>
<p><strong>Methods:</strong> Cross-sectional analysis of consecutive patients hospitalized with ACLD between June 2019 and March 2024 (RH7 registry, NCT04767945), with PEth and AUDIT obtained at admission. Models were adjusted for reported drinking, hemoglobin, disease severity, age and sex.</p>
<p><strong>Results:</strong> We included 393 patients (median Model for End-Stage Liver Disease [MELD] score 20; alcohol-related liver disease 68%). PEth rose with AUDIT category: median 0 (IQR 0&ndash;42), 42 (0&ndash;218) and 105 (0&ndash;436) ng/mL for AUDIT &le;7, 8&ndash;14 and &ge;15 (Spearman &rho; 0.37, 95% CI 0.29&ndash;0.45). Of 199 patients reporting low-risk drinking, 51 (26%) had a positive PEth (&ge;35 ng/mL), whereas 77 of 194 (40%) reporting hazardous or harmful drinking had a negative PEth. Interhospital transfers (26%) reported heavier drinking but had lower PEth than direct admissions (adjusted difference &minus;131 ng/mL, 95% CI &minus;198 to &minus;64). Among patients reporting hazardous or harmful drinking, PEth was negative in 47% with moderate-to-severe anemia versus 29% with no or mild anemia (adjusted OR 2.10, 95% CI 1.15&ndash;3.83), partly confounded by disease severity. PEth did not predict mortality beyond MELD.</p>
<p><strong>Conclusions:</strong> PEth reveals possible underreporting in one in four inpatients with ACLD who report low-risk drinking. However, a low or negative PEth does not exclude recent drinking after interhospital transfer or in moderate-to-severe anemia; here, PEth should be interpreted with the AUDIT and clinical history.</p></div>
<ul class="impl"><li>Data &mdash; <a href="https://doi.org/10.17632/67phfrkhsr.1">Mendeley Data</a></li></ul>
</div>
</details>
<details>
<summary>Prospective Study on Time-to-Tertiary Care in Alcohol-Associated Hepatitis: Space&ndash;Time Coordinates as Prognostic Tool and Therapeutic Target (with Ľubomír Skladaný et al., <a href="https://doi.org/10.1093/alcalc/agae092"><strong><em>Alcohol and Alcoholism</em></strong>, 2025, 60 (2), agae092</a>)</summary>
<div class="reveal">
<div class="abstract"><p><strong>Background &amp; Aims:</strong> Alcohol-associated hepatitis (AH) frequently triggers acute decompensation (AD) in cirrhosis, with severe AH linked to high short-term mortality, especially in acute-on-chronic liver failure. Current corticosteroid treatments have limited efficacy, highlighting the need for new therapies. We hypothesized that severe AH outcomes are influenced by early specialized care; thus, we examined the impact of time-to-tertiary care (TTTc).</p>
<p><strong>Methods:</strong> Adults with cirrhosis or advanced chronic liver disease were enrolled (RH7, NCT04767945). AH was diagnosed using National Institute on Alcohol Abuse and Alcoholism criteria. Primary admission site, TTTc, and adverse outcomes (death or liver transplantation) were analyzed. Patients admitted directly to tertiary care were assigned a TTTc of zero.</p>
<p><strong>Results:</strong> Of 221 AD-AH patients, 107 were transferred from secondary care to tertiary care (TTTc &gt;0) and 114 were admitted directly (TTTc = 0). TTTc &gt;0 patients were younger (48.3 vs. 52 years, P = .008) and had more severe disease, as shown by model for end-stage liver disease scores (25.5 vs. 20.8, P &lt; .001) and Maddrey's discriminant function (59.3 vs. 40.6, P &lt; .001). Propensity-score matching yielded 49 case pairs. The Cox model showed that transfer from secondary care was not associated with increased risk, but delayed transfer (days, hazard ratio = 1.03, 95% confidence interval 1.01-1.05) independently predicted adverse outcomes.</p>
<p><strong>Conclusions:</strong> Delayed initiation of specialized care adversely impacts outcomes in AD-AH. If validated, timely care bundles could improve AH survival, similar to sepsis or vascular syndromes.</p></div>
</div>
</details>
<details>
<summary>Frailty in Nonalcoholic Fatty Liver Cirrhosis: A Comparison with Alcoholic Cirrhosis, Risk Patterns, and Impact on Prognosis (with Ľubomír Skladaný et al., <a href="https://doi.org/10.1155/2021/5576531"><strong><em>Canadian Journal of Gastroenterology and Hepatology</em></strong>, 2021, 5576531</a>)</summary>
<div class="reveal">
<div class="abstract"><p><strong>Background:</strong> Physical frailty increases susceptibility to stressors and predicts adverse outcomes of cirrhosis. Data on disease course in different etiologies are scarce, so we aimed to compare the prevalence and risk factors of frailty and its impact on prognosis in nonalcoholic fatty liver (NAFLD) and alcoholic (ALD) cirrhosis.</p>
<p><strong>Patients and Methods:</strong> Cirrhosis registry RH7 operates since 2014 and includes hospitalized patients with decompensated cirrhosis, pre-LT evaluation, or curable hepatocellular carcinoma (HCC). From the RH7, we identified 280 ALD and 105 NAFLD patients with at least 6 months of follow-up.</p>
<p><strong>Results:</strong> Patients with NAFLD compared with ALD were older and had a higher proportion of females, higher body mass index (BMI) and mid-arm circumference (MAC), lower MELD score, CRP, and lower proportion of refractory ascites. The liver frailty index did not differ, and the prevalence of HCC was higher (17.1 vs. 6.8%, p=0.002). Age, sex, serum albumin, and C-reactive protein (CRP) were independent predictors of frailty. In NAFLD, frailty was also associated with BMI and MAC and in ALD, with the MELD score. The Cox model adjusted for age, sex, MELD, CRP, HCC, and LFI showed that NAFLD patients had higher all-cause mortality (HR = 1.88 95% CI 1.32-2.67, p &lt; 0.001) and were more sensitive to the increase in LFI (HR = 1.51, 95% CI 1.05-2.2).</p>
<p><strong>Conclusion:</strong> Patients with NAFLD cirrhosis had a comparable prevalence of frailty compared to ALD. Although prognostic indices showed less advanced disease, NAFLD patients were more sensitive to frailty, which reflected their higher overall disease burden and led to higher all-cause mortality.</p></div>
</div>
</details>
<details>
<summary>Using LDA to Model Changes in Perceived Sentiment while Reading &ndash; an Explorative Analysis (with Ľuboš Steskal, <a href="https://lukaslaffers.github.io/files/hltia2016.pdf"><strong><em>Workshop on Human Language Technology and Intelligent Applications (HLT-IA)</em></strong>, 2016</a>)</summary>
<div class="reveal">
<div class="abstract"><p>In this paper we address the question of human reading. We use an LDA based document classifier as a computational way to represent a person&rsquo;s mental state while she is engaged in reading. To illustrate the behaviour of our approach, we will analyze a corpus of climate change related blogs covering both sceptical and accepting positions in the debate. We show that the model exhibits many desirable properties for reading analysis and we will use it to infer the latent sentiment of a person while reading a given text. We then use this method to compare how different people perceive the same document and argue for potential use-cases of such a method.</p></div>
</div>
</details>
</div>
</details>

Grants
======

- **VEGA 1/0645/26** — Causal inference in econometric models (principal investigator, 2026—2028)
- **APVV-21-0360** — Applying machine learning methods to support labour market policy making (2022—2026)
- **COST-CA21163** — Text, functional and other high-dimensional data in econometrics: New models, methods, applications (member of MC for Slovakia)
- **VEGA 1/0398/23** — Causality and machine learning in econometric models (principal investigator, project chosen among those that achieved high significance, 2023—2025)
- **VEGA 1/0692/20** — Sensitivity analysis in econometric models (principal investigator, [project chosen among those that achieved high significance](https://www.minedu.sk/data/att/d13/26852.d2c86e.xlsx). 2020—2022)
- **APVV-17-0329** — Generating scientific information to support labour market policy making (received rating: Excellent, 2017—2021)
- **VEGA 1/0843/17** - Econometric methods for identification of average treatment effects (principal investigator, [project chosen among those that achieved high significance](https://www.minedu.sk/data/att/20333.xls). 2017—2019)

Theses
======

- **doc.** [Essays in econometrics of model uncertainty](https://lukaslaffers.github.io/files/hab_thesis_Laffers_public.pdf) (2024, MUNI)
- **PhD.** [Essays in Partial Identification](https://lukaslaffers.github.io/files/Dissertation+Laffers.pdf) (2014, NHH)
- **Mgr.** [Empirical likelihood estimation of interest rate diffusion model](http://www.iam.fmph.uniba.sk/studium/efm/diplomovky/2009/laffers/diplomovka.pdf) (2009, UK)

Refereeing
======

- **Econometrics & Economics:** Journal of Econometrics, Quantitative Economics, Journal of Human Resources, Journal of Environmental Economics and Management, Journal of Applied Econometrics, Oxford Bulletin of Economics and Statistics, Economics Letters, Empirical Economics, Journal of Econometric Methods, Applied Economics, Ekonomický časopis
- **Statistics:** Journal of the Royal Statistical Society: Series C (Applied Statistics), European Journal of Operational Research, Advances in Statistical Analysis, Journal of Statistical Computation and Simulation, Journal of Data Science, Research in Statistics
- **Biostatistics & Medicine:** Biometrics, Statistical Methods in Medical Research
- Social Policy Institute (SVK), Institute for Healthcare Analyses (SVK), VEGA grant scheme (SVK), Luxembourg National Research Fund, Riksbankens jubileumsfond
- PhD committee: University of St. Gallen, CERGE-EI, Comenius University
