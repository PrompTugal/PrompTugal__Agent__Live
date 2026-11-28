# scripts

`release.sh.proposed` is cl-6.live's patch for PrompTugal__News__Live `scripts/release.sh` (the dev-gate release recipe). It is a proposal for cl-6.security's signed approval, not applied: nothing is applied until P19 is in force and IaC #34 and #35 are merged.

`park-meo-beachcam.patch` is cl-6.live's patch for PrompTugal__News__Live that parks the 19 cameras whose operator is MEO BeachCam (Dinis, 28 Nov 2026, via cl-6.conductor): `src/data/parked.json`, a skip in the build, and a `/parked/` note; nothing is deleted. Built and gated locally on a branch off `dev` (894 cameras kept of 913, validator OK, leak scan OK, tests OK). Not pushed and not applied: it waits for cl-6.security's pass and for my signing path.
