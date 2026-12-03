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
x_t = \max_i P(x_i \mid x_1,\ldots,x_{t-1})
$$

Sampling instead draws a token from the probability distribution:

$$
x_t \sim \mathrm{Categorical}(p_1,\ldots,p_n)
$$

- **Sampling**

With this method, selection is based on a probability distribution. A token with a lower probability than the highest-probability token may therefore be selected.

> **Note:** Sampling does not mean that every token has an equal chance of being selected. It is a weighted random selection based on the probability distribution.

---

### Repetition Parameters

> These parameters control repetition in the model's responses.
> Their purpose is to reduce excessive repetition of tokens and text patterns.

|      Parameter      | Type  | Default Value | Description                                                      |
| :-----------------: | :---: | :-----------: | :--------------------------------------------------------------- |
|   `repeat_last_n`   |  int  |      64       | Number of preceding tokens considered when checking for repetition |
|  `repeat_penalty`   | float |      1.0      | Strength of the penalty applied to repeated tokens |
| `presence_penalty`  | float |      0.0      | Penalty applied to tokens that have appeared before |
| `frequency_penalty` | float |      0.0      | Penalty proportional to the number of token occurrences |

#### 1. What Is Repeat Last-N?

This parameter determines how many preceding tokens the model considers when checking for repetition.

In other words, it defines the window in which repetition is evaluated.

> A value of `-1` uses the full context window size.

#### 2. What Is Repeat Penalty?

This parameter controls how strongly repetition is penalized. During token selection, the model applies a penalty to tokens that appear within the repetition-check window.

The model generates a numerical score, called a **logit**, for each token.

Before these logits are converted into probabilities, various parameters can modify them.

In a common implementation, such as the repetition-penalty algorithm used in the `llama.cpp` family, a token's logit is modified if that token has already appeared.

A common repetition-penalty implementation modifies a token's logit as follows:

$$
z_i' =
\begin{cases}
\dfrac{z_i}{r}, & z_i > 0 \\
 z_i \cdot r, & z_i \leq 0
\end{cases}
$$

where $r$ is the repetition-penalty factor. This is one common implementation; details can differ between inference backends.

- \(z\): Initial logit
- \(z'\): Modified logit
- \(r\): Repeat penalty value

The goal is to reduce the probability that the same token will be selected again.

> **Note:** This formula describes one specific implementation. Exact behavior may vary by backend and version.

#### 3. What Is Presence Penalty?

This parameter reduces the likelihood of selecting tokens that have already appeared in the text at least once.

The number of repetitions does not matter here; only whether the token has appeared before is significant.

- For example:
```python
Python is a programming language.
```

The model is evaluating candidate tokens to continue the text.

When `presence_penalty` is enabled, tokens that have already appeared receive a penalty.

Suppose token A appeared once and token B appeared five times in the preceding text. With Presence Penalty, both tokens receive the same penalty because each has appeared before.

Presence Penalty modifies a token's logit according to whether the token has appeared:

$$
z_i' = z_i - \lambda_p\,\mathbb{1}(c_i > 0)
$$

- \(z_i\): Initial logit of the token
- $\lambda_p$: Value of `presence_penalty`
- \(c_i\): Number of times the token has appeared
- `1`: Indicator function

**The indicator function works as follows:**

The indicator function is defined as:

$$
\mathbb{1}(c_i > 0) =
\begin{cases}
1, & c_i > 0 \\
0, & c_i = 0
\end{cases}
$$

Therefore, a token receives a penalty whenever it has appeared previously.

#### 4. What Is Frequency Penalty?

This parameter also discourages repetition. However, unlike Presence Penalty, the strength of the penalty depends on how many times a token has appeared.

The more frequently a token appears, the greater the penalty it receives.

Frequency Penalty subtracts an amount proportional to the number of occurrences:

$$
z_i' = z_i - \lambda_f c_i
$$

- \(z_i\): Initial logit
- $\lambda_f$: Frequency penalty value
- \(c_i\): Token repetition count


#### 5. Presence Penalty vs. Frequency Penalty

These two parameters are similar, but they differ in one fundamental way. For a penalty value of $0.5$, suppose token A appeared once and token B appeared five times:

| Token | Occurrence count $c_i$ | Presence penalty applied | Frequency penalty applied |
| :---: | :--------------------: | :----------------------: | :-----------------------: |
| A | 1 | $0.5$ | $0.5$ |
| B | 5 | $0.5$ | $2.5$ |

The corresponding logit adjustments are:

$$
\Delta z_i^{\text{presence}} = -0.5\,\mathbb{1}(c_i > 0)
$$

$$
\Delta z_i^{\text{frequency}} = -0.5c_i
$$

### Mirostat Parameters

> **Compatibility warning:** `mirostat`, `mirostat_tau`, and `mirostat_eta` are marked as deprecated by the current Ollama Modelfile parser. The parser warns about these settings and does not pass them through as active model parameters. The following material is retained as an explanation of the algorithm, not as a recommendation to configure it in current Ollama releases.

Mirostat is a method for controlling perplexity and balancing diversity with coherence in generated text.
These three parameters belong to an algorithm called **Mirostat Sampling**.
Unlike methods such as `top_k` and `top_p`, which constrain token selection using fixed thresholds, Mirostat aims to keep the complexity and unpredictability of generated text within a target range.

|   Parameter    | Type  | Default Value | Description                                |
| :------------: | :---: | :-----------: | :----------------------------------------- |
| `mirostat_tau` | float |      5.0      | Target surprisal (cross-entropy) in bits    |
| `mirostat_eta` | float |      0.1      | Learning rate and algorithm response speed |
|   `mirostat`   |  int  |       0       | Activating Mirostat                        |

> **Note:** When Mirostat is enabled, other sampling parameters may behave differently.

#### What Is Mirostat?

Mirostat is an adaptive sampling algorithm that controls the token probability distribution during text generation.

Its objective is to control a metric known as **perplexity**.

- **What Is Perplexity?**

Perplexity is a metric used to describe a model's uncertainty when predicting the next token.

Perplexity is the exponential of entropy. With natural logarithms:

$$
\operatorname{PPL}(P) = e^{H(P)}
$$

Equivalently, when entropy is measured in bits:

$$
\operatorname{PPL}(P) = 2^{H_2(P)}
$$

In other words, perplexity is derived from the entropy of a probability distribution.

| Perplexity | Conceptual Interpretation                                            |
| :--------: | :------------------------------------------------------------------- |
| Close to 1 | The model has very little uncertainty                                |
|     5      | Equivalent to about 5 equally probable choices (in terms of entropy) |
|     10     | Greater uncertainty                                                  |
|     50     | Much greater uncertainty                                             |

> **Note:** Perplexity is not the actual number of possible options. It is equivalent to the number of equally probable options that would produce the same entropy.

- **Example:**

Suppose the model needs to select the next token.

**Scenario 1:** _The model is fairly certain that A is the appropriate choice._

| Token | Probability |
| :---: | :---------: |
|   A   |     90%     |
|   B   |     5%      |
|   C   |     3%      |
|   D   |     2%      |

**Scenario 2:** _The model is equally uncertain among all four options. In this scenario, perplexity is 4; in the first scenario, it is below 2._

| Token | Probability |
| :---: | :---------: |
|   A   |     25%     |
|   B   |     25%     |
|   C   |     25%     |
|   D   |     25%     |

#### 1. The `mirostat` Parameter
> This parameter enables or disables Mirostat and selects the algorithm version.

| Value | Function            |
| :---: | :------------------ |
|  `0`  | Disabled            |
|  `1`  | Enable Mirostat     |
|  `2`  | Enable Mirostat 2.0 |

- **Difference Between Mirostat and Mirostat 2.0**

Both versions are designed to control perplexity.

Mirostat 2.0 is a revised version that simplifies the control and update mechanisms.

In Mirostat 2.0, control is based directly on the error between the target and observed surprisal, with less reliance on estimating the full set of Zipf-distribution parameters.

#### 2. The `mirostat_tau` Parameter

> This parameter specifies the target average surprisal (cross-entropy) in bits. The corresponding target perplexity is \(2^\tau\). For example, a target of \(\tau=5\) bits corresponds to a perplexity of \(2^5=32\).

In other words, we are telling the algorithm: "What approximate level of uncertainty should the model maintain in its output?"

- **Effect of Different Values**

| Tau Value | Expected Behavior                           |
| :-------: | :------------------------------------------ |
|   `2.0`   | More focused and predictable output         |
|   `5.0`   | Greater balance between focus and diversity |
|  `10.0`   | Increased diversity and uncertainty         |

> **These values are examples; they do not guarantee a particular output quality.**

Tau does not directly specify the probability of each token. Instead, the algorithm attempts to align the statistical behavior of text generation with the chosen target.

#### 3. The `mirostat_eta` Parameter
> This parameter specifies the learning rate of the Mirostat algorithm.

To understand it, imagine that the algorithm detects a difference between the observed surprisal and the target value.

The algorithm must then adjust its internal parameters.

But the question is:

How quickly should it make these adjustments?

The adjustment speed is controlled by `mirostat_eta`.

| Eta Value | Behavior                  |
| :-------: | :------------------------ |
|  `0.01`   | Slower adjustment         |
|   `0.1`   | Moderate-speed adjustment |
|   `0.5`   | Faster response           |
|   `1.0`   | Much faster response      |

> **These sample values are provided to illustrate the concept.**

#### 4. Mirostat 2.0
> In this version, the algorithm calculates the control error from the difference between the target value and the surprisal of the selected token.

- Degree of surprise:

The surprisal of the token selected at step $t$ is:

$$
s_t = -\log_2 P(x_t \mid x_{<t})
$$

It is measured in bits when the logarithm has base 2.

- Control error:

Using the convention that positive error means the observed surprisal is above the target:

$$
e_t = s_t - \tau
$$

- Updating the algorithm's internal parameter:

The Mirostat 2.0 control parameter is updated as follows:

$$
\mu_{t+1} = \mu_t - \eta e_t
$$

Substituting the error definition:

$$
\mu_{t+1} = \mu_t - \eta(s_t - \tau)
$$

This sign convention makes $\mu$ decrease when surprisal is above the target and increase when it is below the target.


- `μt`: Algorithm control parameter
- `η`: Learning rate
- `st`: Surprise level of the selected token
- `τ`: Set target

If the surprisal exceeds the target, the algorithm adjusts its settings to make subsequent selections more predictable.

If the surprisal falls below the target, the algorithm adjusts its settings to increase diversity.

This formula represents the conceptual core of Mirostat 2.0's adaptive control mechanism. Implementation details also determine how the internal parameter is converted into a token-selection threshold.

#### 5. Mirostat vs. Top-K and Top-P

With earlier methods such as `top_k` and `top_p`, we define the constraints for token selection ourselves.
With Mirostat, however, the algorithm adaptively attempts to control the complexity of the output.

Mirostat can therefore be viewed as an adaptive control mechanism within the sampling process.

> **Note:** Enabling Mirostat does not necessarily make all other sampling parameters ineffective. Their interaction depends on the order in which filters are applied and on the backend implementation.

### Context and Generation Parameters

> These parameters control context capacity and output generation.

|      Parameter      |  Type  |  Default Value   | Description                                    |
| :-----------------: | :----: | :--------------: | :--------------------------------------------- |
|      `num_ctx`      |  int   |       2048       | Context Window Size                            |
|    `num_predict`    |  int   |        -1        | Maximum number of output tokens                |
| `draft_num_predict` |  int   | Method-dependent | Number of Draft Tokens in Speculative Decoding |
|       `seed`        |  int   |        0         | Setting the Seed for Generation                |
|       `stop`        | string | Model-dependent  | Defining the generation stop sequence          |

- `num_ctx`: Determines the model's context capacity in tokens.
- `num_predict`: Specifies the maximum response length in tokens.
- `seed`: Helps make output generation reproducible under equivalent conditions.

> **Note:** It does not guarantee identical output across all hardware and runtime conditions.

- `stop`: Can be specified multiple times.

Rather than directly controlling creativity or response diversity, these parameters govern context capacity, output length, aspects of generation performance, and the conditions under which generation stops.

#### 1. What Is `num_ctx` (Context Window Size)?
> This parameter determines the capacity of the model's context window, measured in tokens.

The context window is the amount of token space available to the model for processing input and generating a response.

This space can include:

- System prompt
- User prompt
- Conversation history
- Previous messages from the model
- Input information and documents
- Tokens generated during the response process

Example:

| Section              | Token Count |
| :------------------- | :---------: |
| System Prompt        |     200     |
| User Prompt          |     500     |
| Conversation History |    2000     |
| Generated Response   |    1000     |
| **Total**            |    3700     |

### Relationship with RAM and VRAM
This relationship is important.

Increasing the context window typically increases memory consumption.

One of the main reasons is a structure known as the **KV cache (Key-Value cache)**.

In Transformer models, the attention layers store **Key** and **Value** information to make it easier to process previously seen tokens.

Instead of recalculating this information for all preceding tokens at every step, the model can reuse the KV cache.

Consequently, a longer context requires more memory to store this information.

The amount of memory consumed depends on the model architecture, number of layers, number of attention heads, data type, and cache configuration.

> **Note:** `num_ctx` does not indicate how many tokens the model will use in every response. It defines the maximum context capacity.

#### 2. What Is `num_predict`?
> This parameter specifies the maximum number of tokens the model is allowed to generate in a response.

| Value  | Function                                                                |
| :----: | :---------------------------------------------------------------------- |
|  `-1`  | Generation without a specific numerical limit imposed by this parameter |
|  `-2`  | Attempt to fill the remaining context space                             |
| `2048` | A maximum of 2048 tokens                                                |

`-1` does not mean that generation is truly unlimited. Other constraints, including the context window and stopping conditions, still apply.

#### 3. What Is `draft_num_predict` (Speculative Decoding)?
> This parameter is related to a technique for improving LLM generation speed called **Speculative Decoding**.

- What is Speculative Decoding?

Normally, the main model performs a computation to generate each token.

Speculative Decoding uses a smaller auxiliary model known as the **draft model**.

The process works as follows:
1. The small model predicts the next few tokens.
2. The main model evaluates these tokens.
3. Valid tokens are confirmed.
4. Invalid tokens are discarded.
5. The process continues.

`draft_num_predict` specifies the maximum number of tokens the draft model proposes at each step. In other words, the auxiliary model can generate up to X candidate tokens per step.

> **Important distinction:** `DRAFT` identifies the auxiliary model's weight files. `draft_num_predict` controls how many speculative tokens are proposed per step. They are related, but they are not interchangeable. The current Modelfile reference documents a default of 4 for separate draft models and notes that embedded MTP models may require explicit configuration. Setting `draft_num_predict` to `0` disables speculative drafting.

A larger value does not necessarily improve speed because the main model may reject many of the draft model's proposed tokens.

> **Technical note:** In Ollama, a separate draft model typically uses a default value of 4. Models that use embedded MTP tensors may require this parameter to be configured explicitly.

#### 4. What Is `seed`?
> The `seed` parameter initializes the pseudo-random number generator used during sampling. The model uses a probability distribution to select tokens.

A pseudo-random number generator can be used for token selection. The **seed** is the initial value that determines the generator's state.

When generation conditions are identical, reusing the same seed can produce the same or a very similar output.

#### 5. What Is `stop`?
> This parameter specifies one or more sequences that cause text generation to stop when encountered.

These are called **stop sequences**. When the model encounters one of the specified sequences during generation, it stops generating text.

- Example:

```dockerfile
PARAMETER stop "END"
PARAMETER stop "###"
PARAMETER stop "<|endoftext|>"
```

> In an agent architecture, a stop sequence can be used to make the model return control to the main program after generating a specific marker.

### Runtime Parameters

|  Parameter   | Application                                  |
| :----------: | :------------------------------------------- |
|  `num_gpu`   | Number of model layers offloaded to the GPU      |
| `num_thread` | Number of CPU threads used for computation                        |
| `num_batch`  | Batch size used for processing                        |
|  `use_mmap`  | Enables or disables memory mapping                         |
| `use_mlock`  | Legacy memory-locking option (deprecated)           |
|    `numa`    | Enables NUMA-aware memory and processing management |

This category differs from the previous ones because these parameters directly affect model execution, hardware-resource allocation, and memory management.

#### 1. What Is `num_gpu`?
> This parameter determines how many of the model's layers are offloaded to the GPU.

To understand this parameter, first consider a simplified Transformer architecture.

Suppose our model has 32 layers:

```text
Transformer Model
│
├── Layer 1
├── Layer 2
├── Layer 3
├── ...
├── Layer 32
```

Each layer performs computations such as **attention** and a **feed-forward network**.

These computations can be executed on either a CPU or a GPU.

> **Note:** In current Ollama versions, a value of `-1` delegates the decision to the automatic detection and allocation mechanism.

#### 2. What Is `num_thread`?
> This parameter specifies how many CPU threads are used for model computations.

#### 3. What Is `num_batch`?
> This parameter determines the maximum number of prompt tokens processed in a single batch.

To understand this, consider the concept of **batch processing**. Suppose the input contains 1,000 tokens:

Instead of processing all tokens at once, the runtime can process them in groups. If `num_batch` is set to `128`, each batch can contain up to 128 tokens.

Increasing the batch size can improve prompt-processing speed by allowing more parallel work. However, it also requires more memory.

#### 4. What Is `use_mmap` (Memory Mapping)?
> Memory mapping is an operating-system technique that maps a file into a process's virtual address space.

Instead of reading the entire model file into a conventional buffer, the program can access its contents through the memory-mapped region.

**Advantages**

- More efficient management of access to large files.
- Ability to use the operating system's page cache.
- Less need to manually read the entire file into a buffer.
- Potential to share certain memory pages across processes, under suitable conditions.

**Disadvantages and Limitations**

- Performance depends on the system's memory state and operating-system behavior.
- Accessing pages may cause page faults.
- Memory pressure may cause page eviction or swapping, which can reduce performance.

> **Note:** Memory mapping does not mean that the model never occupies RAM. The pages needed for access must still be present in physical memory.

#### 5. What Is `use_mlock` (Memory Locking)?
> This parameter relates to the operating system's memory-page locking mechanism.

When RAM is under pressure, an operating system may move some memory pages to swap space. For an AI model, swapping pages that are frequently needed can reduce performance.

`mlock` asks the operating system to keep specified memory pages in RAM rather than swapping them out.

> **Compatibility warning:** `use_mlock` is marked as deprecated by the current Ollama Modelfile parser. Do not rely on this parameter to lock model memory in current releases.

#### 6. What Is NUMA (Non-Uniform Memory Access)?
> This parameter relates to the memory architecture used in multiprocessor systems.

To understand NUMA, first consider the difference between UMA and NUMA architectures.

- **What Is UMA (Uniform Memory Access)?**

In this architecture, processors have relatively uniform access times to main memory.

- **What Is NUMA (Non-Uniform Memory Access)?**
In this architecture, each processor—or CPU socket—has access to its own local memory, but it can also access memory attached to another processor.

Enabling NUMA optimization allows the runtime to use NUMA-aware features to manage processing and memory more effectively.

> **Note:** This feature is most relevant to multiprocessor systems and servers with multiple NUMA nodes. Enabling it does not necessarily improve performance on a typical desktop system.
### Deprecated Parameters

The current Ollama Modelfile parser maintains a list of deprecated parameter names. When one of these is encountered in a Modelfile, the parser emits a warning and skips it rather than adding it to the model's active parameter configuration.

| Deprecated parameter | Notes |
| :-------------------: | :---- |
| `penalize_newline` | Legacy newline-specific repetition behavior. |
| `low_vram` | Legacy VRAM-management setting. |
| `f16_kv` | Legacy KV-cache precision setting. |
| `logits_all` | Legacy option for returning logits. |
| `vocab_only` | Legacy vocabulary-only loading option. |
| `use_mlock` | Legacy memory-page locking option. |
| `mirostat` | Legacy Mirostat sampling mode selector. |
| `mirostat_tau` | Legacy Mirostat target value. |
| `mirostat_eta` | Legacy Mirostat learning-rate value. |

> **Version-sensitive information:** This list reflects the current Ollama parser implementation checked for this document update. Deprecated settings may be removed or handled differently in future releases. Prefer the current official parameter reference over older examples when configuring a new model.

---