## Useful .bash_profile

```bash
# build emna (also tip-tools)
emnab() {
pushd ~/;
cabal install ./emna ./tip-tools/tip-spec ./tip-tools/tip-haskell-frontend ./tip-tools/tip-lib;
popd;
}

# Run emna on Reverse.hs (also tip-tools)
emnar() {
pushd ~/emna;
 ./dist/build/emna/emna --prover=z --output=Reverse.proof examples/Reverse.hs
popd;
}

# Build TIP.bnfc (whenever we change the grammar)
tipb() {
pushd ~/tip-tools/tip-lib/src/;
bnfc --make -p Tip.Parser TIPProof.bnfc;
make;
popd;
}
```