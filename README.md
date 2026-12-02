# Trigger Arc TSP

## Për projektin

Në këtë projekt jam marrë me problemin **Trigger Arc TSP**. Qëllimi është me gjetë një cikël që niset prej nyjës `0`, i viziton të gjitha nyjat nga një herë dhe kthehet prapë te `0`, me koston sa ma të vogël.

Ky problem dallon prej TSP-së së zakonshme sepse kostoja e një harku mund të ndryshojë gjatë rrugës. Kur kalohet nëpër një hark trigger, ai mund t’ia caktojë një kosto të re një harku tjetër, nëse ai ende nuk është përdorë. Nëse disa trigger-a ndikojnë në të njëjtin hark, merret parasysh ndryshimi i fundit para se të kalohet nëpër atë hark.

E kam ndërtu programin që me i lexu instancat, me i kontrollu ciklet dhe me e llogaritë koston duke respektu këto rregulla. Për kërkim i kam përdorë Simulated Annealing dhe GRASP. E kam shtu edhe brute force për instanca të vogla, që me pasë mundësi me i krahasu rezultatet me zgjidhjen optimale në ato raste.

## Si me e nisë projektin

Nevojitet Python 3.10 ose më i ri. Projekti nuk kërkon instalim të paketave shtesë. Hape terminalin në folderin kryesor të projektit dhe provoje instancën e vogël:

```powershell
python main.py .\examples\small_instance.txt --algorithm sa --seconds 5 --seed 42
```

Për me përdorë GRASP:

```powershell
python main.py .\examples\small_instance.txt --algorithm grasp --seconds 5 --seed 42 --grasp-iterations 1000 --grasp-alpha 0.25
```

Për me i pa hapat e ciklit dhe ndryshimet që i bëjnë trigger-at, shtoja `--trace` komandës:

```powershell
python main.py .\examples\small_instance.txt --algorithm grasp --seconds 5 --seed 42 --grasp-iterations 1000 --grasp-alpha 0.25 --trace
```

Nëse don me provu instancë tjetër, zëvendësoje rrugën e `small_instance.txt` me rrugën e fajllit të asaj instance.

## Algoritmet që i kam përdorë

### Brute force

Brute force i provon renditjet e mundshme të nyjave dhe e zgjedh ciklin me koston ma të vogël. Për instanca të vogla mundet me shërby si pikë krahasimi, sepse i kontrollon të gjitha renditjet. Kur rritet numri i nyjave, numri i kombinimeve rritet shumë shpejt, prandaj nuk është praktik për instanca të mëdha.

### Simulated Annealing

Simulated Annealing nis prej një cikli të mundshëm dhe gjatë kërkimit provon ndryshime në renditjen e nyjave, si 2-opt, swap dhe reinsertion. Lëvizjet që e ulin koston pranohen; ndonjëherë pranohen edhe lëvizje ma të shtrenjta, që kërkimi me pasë mundësi me dalë prej një zgjidhjeje lokale. Temperatura zvogëlohet gjatë kërkimit.

### GRASP

GRASP-i përsërit ndërtimin dhe përmirësimin e ciklit. Në fazën e ndërtimit zgjedh ndër kandidatë të mirë, por e mban edhe një pjesë të rastësisë. Gjatë kësaj faze i merr parasysh kostot aktive të trigger-ave. Pastaj ciklin e përmirëson me kërkim lokal VND, ku provon 2-opt, swap dhe relocate dhe e llogarit koston e vërtetë të ciklit me trigger-a.

Këta algoritme janë heuristika. Mund të gjejnë zgjidhje të mira, por nuk garantojnë që çdo herë e gjejnë optimumin global. Brute force mund ta gjejë optimumin për instanca të vogla, por jo në kohë praktike për instanca të mëdha.

## Parametrat kryesorë

- `--algorithm sa` ose `--algorithm grasp` e zgjedh algoritmin.
- `--seconds` e cakton kufirin kohor të kërkimit.
- `--seed` e cakton fillimin e rastësisë. I njëjti seed ndihmon me e përsëritë provën; numri ma i madh nuk do të thotë automatikisht kosto ma e vogël.
- `--iterations` dhe `--restarts` përdoren nga Simulated Annealing.
- `--grasp-iterations` e cakton numrin maksimal të cikleve që provon GRASP-i.
- `--grasp-alpha` e kontrollon sa e gjerë është lista e kandidatëve të GRASP-it. Vlera `0` e kufizon zgjedhjen te kandidatët me koston fillestare ma të ulët, ndërsa `1` lejon krejt kandidatët.
- `--trace` e shfaq zgjidhjen hap pas hapi dhe ndryshimet e kostove nga trigger-at.

Programi e shfaq `cost`, ciklin e nyjave (`node_cycle`) dhe ID-të e harqeve (`arc_ids`). Kosto ma e vogël është ma e mirë për të njëjtën instancë.

## Testet

Për me i ekzekutu testet automatike prej folderit kryesor:

```powershell
python -B -m unittest discover -s tests -v
```

Testet i kontrollojnë leximin e instancës, vlefshmërinë e ciklit, llogaritjen e trigger-ave, harqet paralele, kostot dhjetore dhe një zgjidhje GRASP.

## Si me i krahasu rezultatet

Kur i krahasoj SA dhe GRASP, i përdor të njëjtat instanca, të njëjtin kufi kohor dhe seed-e të njëjta. Është ma mirë me bo disa prova me seed-e të ndryshme dhe me i krahasu koston mesatare dhe ma të mirën. Një provë e vetme nuk mjafton me thanë se cili algoritëm është gjithmonë ma i mirë.

Në instancat e vogla, rezultatin e SA ose GRASP mundem me e krahasu me brute force. Në instancat e mëdha, pa optimum ose rezultat reference, koston mundem me e krahasu mes algoritmeve dhe ekzekutimeve, por nuk mundem me pohu që e kam gjetë optimumin.

Kur e ekzekutoj projektin në Kaggle Notebook, programi prapë e shfaq koston e zgjidhjes. Kjo është kosto lokale e instancës dhe nuk është score zyrtar i Kaggle-ut ose i portalit MESS. Për score zyrtar duhet me u përdorë gara dhe vlerësuesi përkatës.

## Organizimi i fajllave

- `main.py` e nis programin dhe i merr parametrat prej terminalit.
- `parser.py` i lexon instancat tekstuale dhe i kontrollon marrëdhëniet.
- `graph.py` i ruan nyjat, harqet dhe trigger-at.
- `solution.py` e kontrollon ciklin dhe e llogarit koston.
- `metaheuristic.py` i përmban Simulated Annealing dhe GRASP.
- `brute_force.py` e provon brute force për instanca të vogla.
- `trigger_arc_tsp.py` i ekspozon funksionet kryesore për përdorim nga pjesët tjera të Python-it.
- `examples/` i përmban instancat shembull, ndërsa `tests/` i përmban testet automatike.
