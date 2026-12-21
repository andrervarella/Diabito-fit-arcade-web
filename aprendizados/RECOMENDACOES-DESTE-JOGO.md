# Recomendações para este jogo — DIABITO FIT ARCADE (12 minigames, React/DOM)

> Escolhidas pelo Claude em 20/12/2026 a partir de `APRENDIZADOS-GAME-DEV.md` (40 vídeos do @devaiana.games), olhando o gênero e o estágio deste jogo. São **recomendações**, não decisões aprovadas: aplicar uma por entrega, testar no Android e registrar no arquivo de decisões. Se alguma conflitar com decisão já aprovada pelo André, vale a decisão aprovada.
> Ordem = prioridade (o que mais melhora o jogo primeiro).

> Aplicar na branch de fonte `codex/diabito-journey-v2`, nunca no build publicado.

1. **Interface que desliza (Lerp):** pontuação contando, barras enchendo e botões crescendo com transição CSS, nada mudando de uma vez.
2. **Acerto de pose com camadas:** pisca/brilho no Diabito, partículas, som com tom variado, onomatopeia curta; erro com reação clara também.
3. **Toque guardado** nos minigames de ritmo/tempo (~120 ms).
4. **Escada entre os 12 minigames com respiro**; tutorial sem texto (a tela mostra a pose).
5. **Campeonato com entrada:** adversário/jurado revelado, nome grande, música muda.
6. **Medalhas e troféus com revelação** (build-up, luz, som grave).
7. **Pontuação e barras presas** entre 0 e o máximo.
8. **Sprites sem borrão:** escala inteira e mesmo tamanho de pixel; respeitar o Diabito canônico.
9. **Teste de regressão por bug** e FPS no Android.
