
# overview
|                    | flamingo 3B | flamingo-mini (ours) | flamingo-tiny (ours)
| ---                | ---        | ---      | ---      |
| **language model** | chinchilla | OPT-350m | OPT-125m |
| # params           | 1.4B       | 350m     | 125m     |
| # layers           | 24         | 24       | 16       |
| # heads            | 16         | 16       | 12       |
| embedding size     | 2048       | 1024     | 768      |
| number of tokens   | 32000      | 50256    | 50256    |
|                    |            |          |          |
| **vision encoder** | NFNet-F6   | ViT-L    | ViT-L    |
| output shape       | ---        | 257 x 1024  | 257 x 1024  |
|                    |            |          |          |
| **resampler**      |            |          |          |
| # params           |            |          |          |
| # heads            | 16         | 16       | 8        |
| # layers           | 6          | 6        | 6        |
| hidden size        | 1536       | 1024     | 1024     |
| KV size            | 128        | 128      | 64       |
| # latents          | 64         | 64       | 64       |
| activation function | sq. ReLU  | sq. ReLU | sq. ReLU |
|                    |            |          |          |
| **xattn dense**    |            |          |          |  
| # params           |            |          |          |
| # heads            | 16         | 16       | 8        |
| # layers           | 24         | 24       | 12       |
| hidden size        | 2048       | 1024     | 768      |
| KV size            | 128        | 128      | 64       |
| activation function | sq. ReLU  | sq. ReLU | sq. ReLU |
| freq               | every      | every    | every    |

# flamingo-mini #
TODO


# flamingo-tiny #
TODO