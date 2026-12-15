# beta-barrel-HMM
An HMM strategy for predicting β-barrel outer membrane protein topology. Work in progress.

# Background
Transmembrane β-barrel (TMB) proteins are present in the outer membranes of Gram-negative
bacteria, mitochondria, and chloroplasts. They have a wide variety of functions, including
roles as porins and transporters. 

The task of structure determination for TMBs is challenging due to their insolubility;
empirical structure determination therefore generally requires specialized techniques such
as detergent solubilization, bicelles, or lipidic cubic phase crystallization (Fairman et
al. 2011). At the same time, the extracellular residues of TMBs in pathogenic bacteria can
be targeted by vaccines (Delgado et al. 2024) and therapeutics (Storek et al. 2018), and
understanding the topology of TMBs—which residues are extracellular, intracellular, and
embedded in the membrane—can assist in the design of such interventions.

The most accurate methods for computational TMB topology prediction have historically used
hidden Markov models (HMMs; Bagos et al. 2005). Current methods using HMMs include PRED-TMBB2
(Tsirigos et al. 2016) and BOCTOPUS2[^boctopus] (Hayat et al. 2016). More recently, a deep
learning–based method, DeepTMHMM (Hallgren et al. 2022), has been introduced that predicts the
topology of both α-helical and β-barrel transmembrane proteins. However, HMMs still have
advantages in that their parameters are directly interpretable and their state architecture
can explicitly encode known structural features of TMBs. 

Here, I implement an HMM-based strategy for TMB topology prediction. The model is trained on
experimental structures from the OPM database and evaluated in comparison to other available
techniques.

# References

Bagos, P. G., Liakopoulos, T. D., & Hamodrakas, S. J. (2005). Evaluation of methods for predicting the topology of beta-barrel outer membrane proteins and a consensus prediction method. BMC Bioinformatics, 6, 7. https://doi.org/10.1186/1471-2105-6-7

Delgado, K. N., Caimano, M. J., Orbe, I. C., Vicente, C. F., La Vake, C. J., Grassmann, A. A., Moody, M. A., Radolf, J. D., & Hawley, K. L. (2024). Immunodominant extracellular loops of *Treponema pallidum* FadL outer membrane proteins elicit antibodies with opsonic and growth-inhibitory activities. PLOS Pathogens, 20(12), e1012443. https://doi.org/10.1371/journal.ppat.1012443

Fairman, J. W., Noinaj, N., & Buchanan, S. K. (2011). The structural biology of β-barrel membrane proteins: A summary of recent reports. Current Opinion in Structural Biology, 21(4), 523–531. https://doi.org/10.1016/j.sbi.2011.05.005

Hallgren, J., Tsirigos, K. D., Pedersen, M. D., Almagro Armenteros, J. J., Marcatili, P., Nielsen, H., Krogh, A., & Winther, O. (2022). DeepTMHMM predicts alpha and beta transmembrane proteins using deep neural networks. bioRxiv. https://doi.org/10.1101/2022.04.08.487609

Hayat, S., Peters, C., Shu, N., Tsirigos, K. D., & Elofsson, A. (2016). Inclusion of dyad-repeat pattern improves topology prediction of transmembrane β-barrel proteins. Bioinformatics, 32(10), 1571–1573. https://doi.org/10.1093/bioinformatics/btw025

Storek, K. M., Auerbach, M. R., Shi, H., Garcia, N. K., Sun, D., Nickerson, N. N., Vij, R., Lin, Z., Chiang, N., Schneider, K., Wecksler, A. T., Skippington, E., Nakamura, G., Seshasayee, D., Koerber, J. T., Payandeh, J., Smith, P. A., & Rutherford, S. T. (2018). Monoclonal antibody targeting the β-barrel assembly machine of *Escherichia coli* is bactericidal. Proceedings of the National Academy of Sciences, 115(14), 3692–3697. https://doi.org/10.1073/pnas.1800043115

Tsirigos, K. D., Elofsson, A., & Bagos, P. G. (2016). PRED-TMBB2: Improved topology prediction and detection of beta-barrel outer membrane proteins. Bioinformatics, 32(17), i665–i671. https://doi.org/10.1093/bioinformatics/btw444


[^boctopus]: BOCTOPUS2 makes residue-level predictions using SVMs and uses an HMM only for global topology.
