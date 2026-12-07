# Backtest poisson-1.1 contre poisson-2.0 (2026-12-07T15:28 UTC)

Matchs évalués : saison 2026 (réglage) 2791, saison 2027 (validation) 74. Avant chaque match, au moins 30 matchs de la même saison.

Plus bas = meilleur pour Brier et perte logarithmique (ll). Précision = issue la plus probable juste.

## Réglage (saison précédente) : toutes les variantes

| Modèle (saison 2026) | Matchs | Brier 1X2 | ll 1X2 | Précision | ll +2,5 buts | ll les deux marquent |
|---|---|---|---|---|---|---|
| poisson-1.1 | 2791 | 0,6120 | 1,0210 | 49,3 % | 0,6903 | 0,6929 |
| demi-vie 365 j · ρ 0 · k 5 | 2791 | 0,5971 | 0,9996 | 52,2 % | 0,6870 | 0,6904 |
| demi-vie 540 j · ρ 0 · k 5 | 2791 | 0,5973 | 0,9998 | 52,0 % | 0,6877 | 0,6907 |
| demi-vie 730 j · ρ 0 · k 5 | 2791 | 0,5974 | 1,0000 | 52,0 % | 0,6881 | 0,6909 |
| demi-vie 180 j · ρ 0 · k 5 | 2791 | 0,5973 | 1,0000 | 52,5 % | 0,6856 | 0,6898 |
| demi-vie 365 j · ρ -0.04 · k 5 | 2791 | 0,5976 | 1,0002 | 52,2 % | 0,6870 | 0,6899 |
| demi-vie 540 j · ρ -0.04 · k 5 | 2791 | 0,5977 | 1,0004 | 52,1 % | 0,6877 | 0,6902 |
| demi-vie 180 j · ρ -0.04 · k 5 | 2791 | 0,5978 | 1,0006 | 52,3 % | 0,6856 | 0,6894 |
| demi-vie 730 j · ρ -0.04 · k 5 | 2791 | 0,5979 | 1,0007 | 52,1 % | 0,6881 | 0,6904 |
| demi-vie 540 j · ρ 0 · k 8 | 2791 | 0,5981 | 1,0009 | 52,5 % | 0,6842 | 0,6887 |
| demi-vie 730 j · ρ 0 · k 8 | 2791 | 0,5981 | 1,0009 | 52,4 % | 0,6845 | 0,6889 |
| demi-vie 365 j · ρ 0 · k 8 | 2791 | 0,5981 | 1,0010 | 52,7 % | 0,6836 | 0,6884 |
| demi-vie 540 j · ρ -0.04 · k 8 | 2791 | 0,5986 | 1,0016 | 52,5 % | 0,6842 | 0,6883 |
| demi-vie 730 j · ρ -0.04 · k 8 | 2791 | 0,5986 | 1,0016 | 52,4 % | 0,6845 | 0,6885 |
| demi-vie 365 j · ρ -0.04 · k 8 | 2791 | 0,5986 | 1,0017 | 52,7 % | 0,6836 | 0,6880 |
| demi-vie 180 j · ρ 0 · k 8 | 2791 | 0,5990 | 1,0025 | 52,5 % | 0,6823 | 0,6877 |
| demi-vie 180 j · ρ -0.04 · k 8 | 2791 | 0,5995 | 1,0031 | 52,4 % | 0,6823 | 0,6875 |
| demi-vie 730 j · ρ 0 · k 12 | 2791 | 0,5999 | 1,0035 | 52,6 % | 0,6828 | 0,6877 |
| demi-vie 540 j · ρ 0 · k 12 | 2791 | 0,6000 | 1,0038 | 52,6 % | 0,6824 | 0,6875 |
| demi-vie 730 j · ρ -0.04 · k 12 | 2791 | 0,6004 | 1,0042 | 52,5 % | 0,6828 | 0,6874 |
| demi-vie 365 j · ρ 0 · k 12 | 2791 | 0,6003 | 1,0042 | 52,6 % | 0,6819 | 0,6872 |
| demi-vie 540 j · ρ -0.04 · k 12 | 2791 | 0,6005 | 1,0044 | 52,6 % | 0,6824 | 0,6872 |
| demi-vie 365 j · ρ -0.04 · k 12 | 2791 | 0,6008 | 1,0049 | 52,5 % | 0,6819 | 0,6869 |
| demi-vie 180 j · ρ 0 · k 12 | 2791 | 0,6018 | 1,0066 | 51,9 % | 0,6808 | 0,6867 |
| demi-vie 180 j · ρ -0.04 · k 12 | 2791 | 0,6024 | 1,0073 | 51,8 % | 0,6808 | 0,6865 |

Meilleure variante sur la saison 2026 : **demi-vie 365 j · ρ 0 · k 5**.

## Validation (saison en cours, jamais vue pendant le réglage)

| Modèle (saison 2027) | Matchs | Brier 1X2 | ll 1X2 | Précision | ll +2,5 buts | ll les deux marquent |
|---|---|---|---|---|---|---|
| poisson-1.1 | 74 | 0,6320 | 1,0506 | 47,3 % | 0,6938 | 0,6740 |
| demi-vie 365 j · ρ 0 · k 5 | 74 | 0,6144 | 1,0242 | 51,4 % | 0,7031 | 0,6803 |

## Calibration 1X2 (saison en cours)

| Tranche | v1.1 annoncé → observé (n) | v2.0 annoncé → observé (n) |
|---|---|---|
| 10–20 % | 17,7 % → 16,7 % (6) | 16,7 % → 7,7 % (13) |
| 20–30 % | 26,2 % → 27,4 % (113) | 25,5 % → 25,0 % (104) |
| 30–40 % | 33,7 % → 24,3 % (37) | 35,2 % → 30,6 % (49) |
| 40–50 % | 44,6 % → 46,2 % (52) | 46,0 % → 50,0 % (38) |
| 50–60 % | 53,1 % → 72,7 % (11) | 55,2 % → 72,7 % (11) |
| 60–70 % | 61,5 % → 33,3 % (3) | 64,8 % → 71,4 % (7) |

## Par compétition (saisons évaluées, Brier 1X2)

| Compétition | Matchs | v1.1 | v2.0 |
|---|---|---|---|
| 2. Bundesliga | 85 | 0,6242 | 0,5921 |
| Africa Cup of Nations - Qualification | 74 | 0,6320 | 0,6144 |
| Bundesliga | 67 | 0,6257 | 0,6201 |
| CAF Champions League | 67 | 0,5971 | 0,5473 |
| Canadian Premier League | 87 | 0,5996 | 0,5907 |
| Challenger Pro League | 54 | 0,5972 | 0,5993 |
| Cup | 99 | 0,6998 | 0,6720 |
| Division 1 | 78 | 0,6138 | 0,5824 |
| First League | 150 | 0,6367 | 0,6285 |
| La Liga | 108 | 0,5969 | 0,5882 |
| Ligue 1 | 131 | 0,5994 | 0,5852 |
| Ligue 2 | 85 | 0,6477 | 0,6322 |
| Premier League | 320 | 0,6233 | 0,6122 |
| Primera División | 478 | 0,6125 | 0,6069 |
| Pro League | 84 | 0,5387 | 0,5401 |
| Serie A | 98 | 0,5380 | 0,5356 |
| Super Liga | 89 | 0,5120 | 0,4932 |
| UEFA Champions League | 148 | 0,6021 | 0,5771 |
| UEFA Europa Conference League | 298 | 0,6323 | 0,6099 |
| UEFA Europa League | 140 | 0,6269 | 0,6256 |
| UEFA Nations League | 125 | 0,6145 | 0,5726 |

## Comparaison au marché (matchs avec cotes avant le coup d'envoi : 568)

| Source | Brier 1X2 | ll 1X2 |
|---|---|---|
| Marché (cotes médianes, marge retirée) | 0,5501 | 0,9308 |
| poisson-1.1 | 0,6056 | 1,0118 |
| demi-vie 365 j · ρ 0 · k 5 | 0,5904 | 0,9905 |
| 30 % v1.1 + 70 % marché | 0,5582 | 0,9437 |
| 30 % v2.0 + 70 % marché | 0,5566 | 0,9410 |

Échantillon encore trop petit pour conclure : les cotes de clôture ne sont conservées que depuis la mise en service.
