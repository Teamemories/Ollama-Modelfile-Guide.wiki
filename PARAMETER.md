## PARAMETER: Generation and Runtime Parameters

```dockerfile
PARAMETER <parameter_name> <value>
```

### Sampling Parameters

> These parameters determine how the model selects the next token.

|   Parameter   | Type  | Default Value | Description                                                                                  |
| :-----------: | :---: | :-----------: | :------------------------------------------------------------------------------------------- |
| `temperature` | float |      0.8      | Controls the degree of randomness and diversity in generated responses. |
|    `top_k`    |  int  |      40       | Restricts selection to the K most likely tokens. |
|    `top_p`    | float |      0.9      | Selects tokens based on cumulative probability.                                             |
|    `min_p`    | float |      0.0      | Removes tokens whose probability, relative to that of the most probable token, falls below a specified threshold. |
|    `tfs_z`    | float |      1.0      | Controls Tail-Free Sampling. |
|  `typical_p`  | float |      1.0      | Controls Typical Sampling. |

---

#### How `temperature`, `min_p`, `top_p`, and `top_k` Work

When generating text, a language model selects the next token from a set of possible tokens at each step. The `temperature` parameter influences the probability distribution used for this selection.

#### 1. How Does the Model Select the Next Token?

Suppose we ask the model: **"What is the capital of Iran?"**

After processing the input, the model may assign probabilities to possible next tokens as follows:

| Potential token | Probability |
| :-------------: | :---------: |
|      Tehran       |      80%      |
|      Mashhad      |      10%      |
|      Esfahan      |       5%      |
|      Shiraz       |       3%      |
|   Other Tokens    |       2%      |

- This is called a **probability distribution**.

> The model does not necessarily select the token with the highest probability. Instead, it may choose among the possible tokens using a sampling method.

#### 2. What Is Temperature?

> Temperature controls how concentrated or spread out the token probability distribution is.

In simple terms:

- **Low temperature:** The probability distribution becomes more concentrated around the most likely tokens.
- **High temperature:** Less likely tokens receive a greater relative share of probability, and the distribution becomes more spread out.

#### 3. The Mathematics of Temperature

Before probabilities are calculated, the model produces a numerical score for each possible token. This score is called a **logit**.

The **Softmax** function converts logits into probabilities.

The standard Softmax function is:

$$
P(x_i) = \frac{e^{z_i}}{\sum_{j=1}^{n} e^{z_j}}
$$

When temperature is applied, the Softmax function becomes:

$$
P_T(x_i) = \frac{e^{z_i/T}}{\sum_{j=1}^{n} e^{z_j/T}}
$$

At $T=1$, this is the standard Softmax function. Lower values sharpen the distribution, while higher values flatten it.

| Symbol  | Description                               |
| :-----: | :---------------------------------------- |
| \(P_i\) | Token selection probability               |
| \(z_i\) | Logit Token Value                         |
|  \(T\)  | Temperature value                         |
|  \(e\)  | Euler's number (approximately 2.71828) |
|  \(n\)  | Number of potential tokens                |

Temperature therefore controls how strongly differences between logits affect the resulting probability distribution.

```python
import numpy as np

logits = np.array([4, 2, 1, 0])

def softmax_temperature(logits, temperature):
    scaled = logits / temperature

    exp_values = np.exp(scaled - np.max(scaled))

    probabilities = exp_values / exp_values.sum()

    return probabilities

for t in [0.1, 0.5, 0.7, 1.0, 1.5, 2.0]:
    probabilities = softmax_temperature(logits, t)

    print(f"Temperature = {t}")

    for p in probabilities:
        print(f"{p * 100:.2f}%")

    print("-" * 30)
```

#### 4. Choosing a Temperature in Ollama

| Application                    | Suggested Temperature |
| :----------------------------- | :-------------------: |
| (Data Extraction)              |       0.0 - 0.2       |
| Data Analysis                  |       0.1 - 0.4       |
| Programming                    |       0.1 - 0.5       |
| Answering Scientific Questions |       0.2 - 0.5       |
| General Conversation           |       0.6 - 0.8       |
| Creative Content Creation      |       0.8 - 1.2       |
| Ideation                       |       0.9 - 1.5       |

> These ranges are starting points for experimentation, not universal standards. The recommendations provided for each specific model should also be considered.

#### 5. What Is Top-K?
> `top_k` limits the number of tokens considered during sampling. Only the K tokens with the highest probabilities are retained; all other tokens are discarded.

The probabilities of the retained tokens are then **renormalized** so that their sum is 1 (100%).

For a retained token set $S_k$, the renormalized probability is:

$$
P'(x_i) = \frac{P(x_i)}{\sum_{x_j \in S_k} P(x_j)}
$$

#### 6. What Is Top-P (Nucleus Sampling)?
Instead of limiting the number of tokens to a fixed count, `top_p` selects tokens according to their cumulative probability.

This method is also known as **Nucleus Sampling**. It sorts tokens from highest to lowest probability and accumulates their probabilities.

| Token | Probability | Cumulative probability |
| :---: | :---------: | :--------------------: |
|   A   |     40%     |          40%           |
|   B   |     25%     |          65%           |
|   C   |     15%     |          80%           |
|   D   |     10%     |          90%           |
|   E   |     7%      |          97%           |
|   F   |     3%      |          100%          |

For example, if `top_p` is set to `0.90`:

`A + B + C + D = 90%`

Therefore, four tokens are retained.

#### 7. What Is Min-P?

`min_p` defines a relative threshold for token probabilities.

In other words, it compares each token's probability with the probability of the most likely token.
Any token whose probability falls below this relative threshold is removed.

A token is retained by Min-P when its probability satisfies:

$$
P(x_i) \geq p_{\min} \cdot P_{\max}
$$

where $P_{\max}=\max_j P(x_j)$ and $p_{\min}$ is the configured `min_p` value.

#### 8. What Is Typical-P?

To understand `typical_p`, we first need to introduce a statistical concept:

**Surprisal**

In information theory, the **surprisal** of an event is inversely related to its probability:

The surprisal of a token is defined as:

$$
s(x_i) = -\log P(x_i)
$$

The logarithm base determines the unit of information: base 2 gives bits, while the natural logarithm gives nats.

In other words:
- A high-probability event carries little surprisal.
- A low-probability event carries greater surprisal.

> Typical Sampling does not always select the highest-probability token. Instead, it aims to select tokens whose surprisal is closer to the expected level represented by the model's distribution.

Another important concept is **entropy**, which measures the uncertainty of a probability distribution.

The entropy of the next-token probability distribution is:

$$
H(P) = -\sum_{i=1}^{n} P(x_i)\log P(x_i)
$$

The same logarithm base must be used consistently when comparing surprisal with entropy.

Typical Sampling measures how far each token's surprisal is from the distribution's entropy:

$$
D(x_i) = \left| -\log P(x_i) - H(P) \right|
$$

Tokens are ordered by increasing $D(x_i)$, and candidates are retained until their cumulative probability reaches the `typical_p` threshold.

The lower the value of `D(x_i)`, the closer the token's information content is to the distribution's typical behavior.

> In `top_p`, tokens are sorted by probability.
In `typical_p`, however, the sorting criterion is the information distance from the distribution's entropy.

#### 9. What Is TFS-Z (Tail-Free Sampling)?

To understand this algorithm, note that a token probability distribution is typically uneven.

| Token | Probability |
| :---: | :---------: |
|   A   |     45%     |
|   B   |     25%     |
|   C   |     15%     |
|   D   |     8%      |
|   E   |     4%      |
|   F   |     2%      |
|   G   |     1%      |

In this distribution, the first few tokens account for most of the probability mass, while the tokens near the end have very low probabilities.

Tail-Free Sampling attempts to identify and limit the low-probability end of the distribution—the **tail**—by analyzing changes in the probability distribution.

After sorting token probabilities in descending order, the distribution satisfies:

$$
p_{(1)} \geq p_{(2)} \geq \cdots \geq p_{(n)}
$$

The notation $p_{(i)}$ means the $i$-th probability in this sorted sequence.

The first discrete difference is:

$$
d_i^{(1)} = p_{(i)} - p_{(i+1)}
$$

The second discrete difference is:

$$
d_i^{(2)} = d_i^{(1)} - d_{i+1}^{(1)}
           = p_{(i)} - 2p_{(i+1)} + p_{(i+2)}
$$

TFS uses the magnitude of the second differences and normalizes them:

$$
w_i = \frac{|d_i^{(2)}|}{\sum_j |d_j^{(2)}|}
$$

The cumulative weights are then evaluated against `tfs_z`:

$$
C_k = \sum_{i=1}^{k} w_i
$$

The candidate set is truncated when this cumulative value reaches the configured threshold. This expresses the core TFS procedure; implementations may differ in edge-case handling and minimum-candidate rules.

The original Tail-Free Sampling (TFS) method uses discrete derivatives of the sorted probability distribution to identify changes that may indicate the beginning of its tail. Unlike `top_k`, which retains a fixed number of tokens, and `top_p`, which uses cumulative probability, TFS focuses on the shape of the probability distribution itself.

#### 10. Sampling vs. Greedy Decoding
> How does the model choose the final token from the available candidates?

- **Greedy Decoding**

Greedy decoding selects the token with the highest probability at each step:

$$
x_t = \underset{x_i}{\operatorname{arg\,max}}\; P(x_i \mid x_{<t})
$$

Sampling instead draws a token from the probability distribution:

$$
x_t \sim \operatorname{Categorical}\big(P(\cdot \mid x_{<t})\big)
$$

- **Sampling**

With this method, selection is based on a probability distribution. A token with a lower probability than the highest-probability token may therefore be selected.

> **Note:** Sampling does not mean that every token has an equal chance of being selected. It is a weighted random selection based on the probability distribution.
