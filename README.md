# Tabolu models

Model files for the AI vocal cut in [Tabolu](https://tabolu.vercel.app), a Chrome extension with per-tab volume and karaoke.
The files are in this repository's **Releases** (tag `models-v1`), not in the git tree; Tabolu's Download buttons point there. The list Tabolu shows is
[tabolu.vercel.app/model.json](https://tabolu.vercel.app/model.json).

## Models

| File | What it does | Released by provider |
|---|---|---|
| UVR-MDX-NET-Inst_HQ_5.onnx | Instrumental (karaoke) | 2024-11-25 |
| UVR-MDX-NET-Inst_HQ_4.onnx | Instrumental (karaoke) | 2024-03-08 |
| UVR-MDX-NET-Voc_FT.onnx | Vocals; karaoke is the mix minus them | 2023-06-22 |
| UVR-MDX-NET-Inst_HQ_3.onnx | Instrumental (karaoke) | 2023-06-11 |
| Kim_Vocal_2.onnx | Vocals; karaoke is the mix minus them | 2023-05-19 |
| Kim_Inst.onnx | Instrumental (karaoke) | 2023-04-26 |
| UVR_MDXNET_KARA_2.onnx | Removes the lead singer, keeps backing vocals | 2023-03-20 |
| UVR_MDXNET_9482.onnx | Vocals; small and fast | 2022-07-21 |

All are MDX-Net ONNX models. `SHA256SUMS` in each release lets you check them: `shasum -a 256 -c SHA256SUMS`.
They are byte-identical copies of the originals.

## Credit and licence

These models are **not made by Tabolu**. They come from the [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui)
project (Anjok07 and aufr33) and its model authors, published in UVR's
[model repository](https://github.com/TRvlvr/model_repo/releases/tag/all_public_uvr_models). The MDX-Net architecture is by
[KUIELab](https://github.com/kuielab/mdx-net) (MIT).

UVR's code is MIT-licensed, and its README asks third-party apps that use its models to credit UVR and its developers.
UVR's model repository itself has no licence file, and the training data of these models is not documented. This copy is
kept for availability; no additional rights are granted. If you are a model author and want a file removed, open an issue.
