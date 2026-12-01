---
title: "動差母函數法的例題"
subtitle: "Examples of the Moment Generating Function Method"
layout: topic
collection: teaching_topics
category: "機率概論"
chapter: 3
topic: 26
order: 326
permalink: /lecture-notes/mgf-method-examples/
date: 2026-08-13
published: true
excerpt: "本篇以三道綜合例題演練動差母函數法、Jacobian 法與 cdf 法的搭配運用，包含由獨立變數的 mgf 辨識線性組合分配、推導常態隨機樣本平均數的分配，以及求取獨立均勻變數之和與最大值的分配。"
videos:
  - id: "sW0a_JKWGsI"
    label: "Sec 3.3(b)"
    range: "23:25–35:03 (全片 35:03)"
    duration: "35:03"
    start: 1405
    start_label: "23:25"
    title: "隨機變數的多對一函數轉換 (後半例題)"
    note: "接續同支影片 23:25 起的後半段 (00:00 至 23:25 對應上一篇的多對一轉換流程與 Theorem 3.23)，演練本篇 Example 3.57 與 Example 3.58，並提示 Example 3.59 各小題的解題重點。"
    segments:
      - time: "23:25"
        start: 1405
        label: "Example 3.57 (mgf 法與 Jacobian 法)"
      - time: "25:45"
        start: 1545
        label: "Example 3.58 (常態樣本平均數)"
      - time: "32:58"
        start: 1978
        label: "Example 3.59 (均勻樣本轉換提示)"
---

[上一篇](/lecture-notes/mgf-method-transformations/)先以兩道例題示範多對一的作法，即先做一次維度相同的函數轉換，再把不需要的變數積分掉；接著以 [Theorem 3.23](/lecture-notes/mgf-method-transformations/#thm-mgf-two-to-one) 指出，若各變數彼此[獨立](/lecture-notes/independent-random-variables/#def-indep-r-v)且轉換是線性的，則 $W=\sum_{i=1}^{n}a_i\,X_i+b$ 的 mgf 是 $e^{bt}$ 與各項 mgf 的乘積，並以另外兩道例題由 mgf 的唯一性認出轉換後的分配。

本篇以三道例題繼續演練這個做法。[Example 3.57](#ex-independent-mgf-difference) 先由兩個獨立變數的 mgf 認出線性組合的分配，再由 mgf 的唯一性回推出兩個 pdf，改以 [Jacobian 法](/lecture-notes/many-to-many-transformations/#連續型的-jacobian-法)求出另一個變數的[期望值](/lecture-notes/expectation/#def-expectation)與[變異數](/lecture-notes/variance/#def-variance)；[Example 3.58](#ex-random-sample-mgf-mean) 求隨機樣本之樣本平均的分配；[Example 3.59](#ex-independent-mgf-linear) 則以三個小題處理獨立均勻樣本的和、對數乘積與最大值，其中第一小題將兩變數之和的 pdf 分別以 Jacobian 法與 cdf 法各解一次。

<div id="ex-independent-mgf-difference" class="topic-box topic-box--example" markdown="1">
<div class="topic-box__label">Example 3.57</div>

<div lang="en" markdown="1">
Let $X$ and $Y$ be two independent random variables. Suppose that the mgf of $X$ is

$$
M_{\sssig X}(t)=(1-2t)^{-3},\ t<1/2
$$

and the mgf of $Y$ is

$$
M_{\sssig Y}(t)=(1-3t)^{-2},\ t<1/3
$$

<ol class="topic-list-paren">
  <li>What is the distribution of <span class="text-nowrap">$U=3X+2Y$?</span></li>
  <li>Find the mean and variance of <span class="text-nowrap">$V=\frac{2Y}{\,3X+2Y\,}$.</span></li>
</ol>
</div>

(1) 由於 $X$ $\indep$ <span class="text-nowrap">$Y$，</span>故可知
{: .topic-paren-item}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
M_{\sssig U}(t)=M_{\sssig X}(3t)\,M_{\sssig Y}(2t)=\bigl[1-2(3t)\bigr]^{-3}\bigl[1-3(2t)\bigr]^{-2}=(1-6t)^{-5},\ t<1/6
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{aligned}
M_{\sssig U}(t)&=M_{\sssig X}(3t)\,M_{\sssig Y}(2t)\\[0.45em]
&=\bigl[1-2(3t)\bigr]^{-3}\bigl[1-3(2t)\bigr]^{-2}\\[0.45em]
&=(1-6t)^{-5},\ t<1/6
\end{aligned}
$$

</div>

由 mgf 的唯一性可知
{: .topic-paren-cont}

$$
U=3X+2Y\sim\mathrm{Gamma}(\alpha=5,\beta=6)
$$

(2) 由 mgf 的唯一性可知
{: .topic-paren-item}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
f_{\sssig X}(x)=\frac{1}{\,2^{3}\Gamma(3)\,}x^{3-1}e^{\frac{-x}{2}},\ x>0\quad\text{及}\quad f_{\sssig Y}(y)=\frac{1}{\,3^{2}\Gamma(2)\,}y^{2-1}e^{\frac{-y}{3}},\ y>0
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{gathered}
f_{\sssig X}(x)=\frac{1}{\,2^{3}\Gamma(3)\,}x^{3-1}e^{\frac{-x}{2}},\ x>0\\[0.55em]
\text{及}\quad f_{\sssig Y}(y)=\frac{1}{\,3^{2}\Gamma(2)\,}y^{2-1}e^{\frac{-y}{3}},\ y>0
\end{gathered}
$$

</div>

且
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
\begin{aligned}
f_{\sssig XY}(x,y)&=f_{\sssig X}(x)f_{\sssig Y}(y)=\frac{1}{\,2^{3}\Gamma(3)\,}x^{3-1}e^{\frac{-x}{2}}\times\frac{1}{\,3^{2}\Gamma(2)\,}y^{2-1}e^{\frac{-y}{3}}\\[0.45em]
&=\frac{1}{\,2^{3}\Gamma(3)3^{2}\Gamma(2)\,}x^{3-1}y^{2-1}e^{\frac{-x}{2}+\frac{-y}{3}},\ \ x,y>0
\end{aligned}
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{aligned}
f_{\sssig XY}(x,y)&=f_{\sssig X}(x)f_{\sssig Y}(y)\\[0.45em]
&=\frac{1}{\,2^{3}\Gamma(3)\,}x^{3-1}e^{\frac{-x}{2}}\times\frac{1}{\,3^{2}\Gamma(2)\,}y^{2-1}e^{\frac{-y}{3}}\\[0.45em]
&=\frac{1}{\,2^{3}\Gamma(3)3^{2}\Gamma(2)\,}x^{3-1}y^{2-1}e^{\frac{-x}{2}+\frac{-y}{3}},\\[0.25em]
&\quad x,y>0
\end{aligned}
$$

</div>

令 $U=3X+2Y$ 及 <span class="text-nowrap">$V=\frac{2Y}{\,3X+2Y\,}$，</span>則
{: .topic-paren-cont}

<div class="topic-math-follow-before" markdown="1">

$$
\left\lbrace
\begin{array}{l}
U=3X+2Y\\[0.5em]
V=\dfrac{2Y}{\,3X+2Y\,}
\end{array}
\right.
$$

</div>

<div class="topic-math-follow" markdown="1">

$$
\Rightarrow\
\left\lbrace
\begin{array}{l}
X=\dfrac{U(1-V)}{3}\\[0.7em]
Y=\dfrac{UV}{2}
\end{array}
\right.
$$

</div>

且
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
\mathbf{J}=
\left\lvert
\begin{array}{cc}
\dfrac{\partial x}{\partial u} & \dfrac{\partial x}{\partial v}\\[0.8em]
\dfrac{\partial y}{\partial u} & \dfrac{\partial y}{\partial v}
\end{array}
\right\rvert=
\left\lvert
\begin{array}{cc}
\dfrac{1-v}{3} & \dfrac{-u}{3}\\[0.8em]
\dfrac{v}{2} & \dfrac{u}{2}
\end{array}
\right\rvert=\frac{u}{6}
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{aligned}
\mathbf{J}&=
\left\lvert
\begin{array}{cc}
\dfrac{\partial x}{\partial u} & \dfrac{\partial x}{\partial v}\\[0.8em]
\dfrac{\partial y}{\partial u} & \dfrac{\partial y}{\partial v}
\end{array}
\right\rvert\\[0.6em]
&=
\left\lvert
\begin{array}{cc}
\dfrac{1-v}{3} & \dfrac{-u}{3}\\[0.8em]
\dfrac{v}{2} & \dfrac{u}{2}
\end{array}
\right\rvert=\frac{u}{6}
\end{aligned}
$$

</div>

由 Jacobian 法可知
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
\begin{aligned}
f_{\sssig UV}(u,v)&=f_{\sssig XY}\Bigl(\frac{u(1-v)}{3},\frac{uv}{2}\Bigr)\lvert\mathbf{J}\rvert\\[0.45em]
&=\frac{1}{\,2^{3}\Gamma(3)3^{2}\Gamma(2)\,}\biggl[\frac{u(1-v)}{3}\biggr]^{3-1}\biggl[\frac{uv}{2}\biggr]^{2-1}e^{\frac{-\frac{u(1-v)}{3}}{2}+\frac{-\frac{uv}{2}}{3}}\biggl\lvert\frac{u}{6}\biggr\rvert\\[0.45em]
&=\frac{1}{\,6^{5}\Gamma(2+3)\,}u^{5-1}e^{\frac{-u}{6}}\times\frac{\Gamma(2+3)}{\,\Gamma(2)\Gamma(3)\,}v^{2-1}(1-v)^{3-1},\ \ u>0,\ 0<v<1
\end{aligned}
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{aligned}
f_{\sssig UV}(u,v)&=f_{\sssig XY}\Bigl(\frac{u(1-v)}{3},\frac{uv}{2}\Bigr)\lvert\mathbf{J}\rvert\\[0.45em]
&=\frac{1}{\,2^{3}\Gamma(3)3^{2}\Gamma(2)\,}\biggl[\frac{u(1-v)}{3}\biggr]^{3-1}\\[0.25em]
&\qquad\biggl[\frac{uv}{2}\biggr]^{2-1}e^{\frac{-\frac{u(1-v)}{3}}{2}+\frac{-\frac{uv}{2}}{3}}\biggl\lvert\frac{u}{6}\biggr\rvert\\[0.45em]
&=\frac{1}{\,6^{5}\Gamma(2+3)\,}u^{5-1}e^{\frac{-u}{6}}\\[0.25em]
&\qquad\times\frac{\Gamma(2+3)}{\,\Gamma(2)\Gamma(3)\,}v^{2-1}(1-v)^{3-1},\\[0.25em]
&\quad u>0,\ 0<v<1
\end{aligned}
$$

</div>

則
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
U\sim\mathrm{Gamma}(\alpha=5,\beta=6)\ \indep\ V\sim\mathrm{Beta}(a=2,b=3)
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{gathered}
U\sim\mathrm{Gamma}(\alpha=5,\beta=6)\\[0.45em]
\indep\ V\sim\mathrm{Beta}(a=2,b=3)
\end{gathered}
$$

</div>

可知
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
\mathbb{E}(V)=\frac{2}{\,2+3\,}=\frac{2}{\,5\,},\ \ \ \mathrm{Var}(V)=\frac{2\times3}{\,(2+3+1)(2+3)^{2}\,}=\frac{1}{\,25\,}
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{gathered}
\mathbb{E}(V)=\frac{2}{\,2+3\,}=\frac{2}{\,5\,},\\[0.55em]
\mathrm{Var}(V)=\frac{2\times3}{\,(2+3+1)(2+3)^{2}\,}=\frac{1}{\,25\,}
\end{gathered}
$$

</div>

</div>

<div id="ex-random-sample-mgf-mean" class="topic-box topic-box--example" markdown="1">
<div class="topic-box__label">Example 3.58</div>

<div lang="en" markdown="1">
Let $X_1, \ldots, X_n$ be a random sample from a distribution with mgf

$$
M_{\sssig X}(t)=e^{\mu t+\sigma^{2}\frac{\,t^{2}\,}{2}},\ t\in\mathbb{R}
$$

Find the distribution of the sample mean, <span class="text-nowrap">$\overline{X}=\frac{1}{\,n\,}\sum_{i=1}^{n}X_i$.</span>
</div>

由於 $X_1, \ldots, X_n$ 為隨機樣本，故知道

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
M_{\sssig \overline{X}}(t)=\prod_{i=1}^{n}M_{\sssig X_i}\Bigl(\frac{1}{n}\,t\Bigr)=\prod_{i=1}^{n}e^{\mu\frac{t}{n}+\sigma^{2}\frac{\,\left(\frac{t}{n}\right)^{2}\,}{2}}=e^{\mu t+\frac{\sigma^{2}}{n}\frac{\,t^{2}\,}{2}},\ t\in\mathbb{R}
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{aligned}
M_{\sssig \overline{X}}(t)&=\prod_{i=1}^{n}M_{\sssig X_i}\Bigl(\frac{1}{n}\,t\Bigr)\\[0.45em]
&=\prod_{i=1}^{n}e^{\mu\frac{t}{n}+\sigma^{2}\frac{\,\left(\frac{t}{n}\right)^{2}\,}{2}}\\[0.45em]
&=e^{\mu t+\frac{\sigma^{2}}{n}\frac{\,t^{2}\,}{2}},\ t\in\mathbb{R}
\end{aligned}
$$

</div>

依 mgf 的唯一性可知

$$
\overline{X}\sim\mathcal{N}\Bigl(\mu,\frac{\,\sigma^{2}\,}{n}\Bigr)
$$

</div>

<div id="note-affine-transformation" class="topic-box topic-box--note" markdown="1">
<div class="topic-box__label">Note</div>

樣本平均 (sample mean) 本身即為樣本的線性組合，各觀測值的權重皆為 <span class="text-nowrap">$\frac{1}{n}$。</span>更一般而言，獨立[常態分配](/lecture-notes/normal-distribution/#def-normal) (或聯合常態) 隨機變數經非退化線性組合後仍服從常態分配，此即常態分配特有的**仿射變換 <span lang="en">(affine transformation)</span>** 性質，在後文多元常態分配的矩陣線性轉換中尤為實用。

</div>

<div id="ex-independent-mgf-linear" class="topic-box topic-box--example" markdown="1">
<div class="topic-box__label">Example 3.59</div>

<div lang="en" markdown="1">
Let $X_1,\ldots,X_n$ be independent random variables with common pdf

$$
f_{\sssig X}(x)=\left\lbrace
\begin{array}{c@{\quad}l}
1, & 0<x<1\\[0.4em]
0, & \text{otherwise}
\end{array}
\right.
$$

<ol class="topic-list-paren">
  <li>Find the pdf of <span class="text-nowrap">$X_1+X_2$.</span></li>
  <li>Let <span class="text-nowrap">$Y=-2\ln\prod_{i=1}^{n}X_i$.</span> Find the pdf, mean, and variance of <span class="text-nowrap">$Y$.</span></li>
  <li>Let <span class="text-nowrap">$X_{\sssig (n)}=\max\lbrace X_1,\ldots,X_n\rbrace$.</span> Find the pdf, mean, and variance of <span class="text-nowrap">$X_{\sssig (n)}$.</span></li>
</ol>
</div>

(1) **Jacobian 法**
{: .topic-paren-item}

由於 $X_1$ $\indep$ <span class="text-nowrap">$X_2$，</span>我們有
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
f_{\sssig X_1X_2}(x_1,x_2)=f_{\sssig X_1}(x_1)\,f_{\sssig X_2}(x_2)=1\times1=1,\ \ 0<x_1,x_2<1
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{aligned}
f_{\sssig X_1X_2}(x_1,x_2)&=f_{\sssig X_1}(x_1)\,f_{\sssig X_2}(x_2)\\[0.45em]
&=1\times1=1,\ \ 0<x_1,x_2<1
\end{aligned}
$$

</div>

令 $U=X_1+X_2$ 與 <span class="text-nowrap">$V=X_1$，</span>則
{: .topic-paren-cont}

<div class="topic-math-follow-before" markdown="1">

$$
\left\lbrace
\begin{array}{l}
U=X_1+X_2\\[0.3em]
V=X_1
\end{array}
\right.
$$

</div>

<div class="topic-math-follow" markdown="1">

$$
\Rightarrow\
\left\lbrace
\begin{array}{l}
X_1=V\\[0.3em]
X_2=U-V
\end{array}
\right.
$$

</div>

且
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
\mathbf{J}=
\left\lvert
\begin{array}{cc}
\dfrac{\partial x_1}{\partial u} & \dfrac{\partial x_1}{\partial v}\\[0.8em]
\dfrac{\partial x_2}{\partial u} & \dfrac{\partial x_2}{\partial v}
\end{array}
\right\rvert=
\left\lvert
\begin{array}{cc}
0 & 1\\[0.3em]
1 & -1
\end{array}
\right\rvert=-1
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{aligned}
\mathbf{J}&=
\left\lvert
\begin{array}{cc}
\dfrac{\partial x_1}{\partial u} & \dfrac{\partial x_1}{\partial v}\\[0.8em]
\dfrac{\partial x_2}{\partial u} & \dfrac{\partial x_2}{\partial v}
\end{array}
\right\rvert\\[0.6em]
&=
\left\lvert
\begin{array}{cc}
0 & 1\\[0.3em]
1 & -1
\end{array}
\right\rvert=-1
\end{aligned}
$$

</div>

由 Jacobian 法可知
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
\begin{aligned}
f_{\sssig UV}(u,v)&=f_{\sssig X_1X_2}(v,u-v)\lvert\mathbf{J}\rvert\\[0.45em]
&=1\times\lvert-1\rvert=1,\ \ 0<u<2,\ 0<v<1,\ v<u,\ 0<u-v<1
\end{aligned}
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{aligned}
f_{\sssig UV}(u,v)&=f_{\sssig X_1X_2}(v,u-v)\lvert\mathbf{J}\rvert\\[0.45em]
&=1\times\lvert-1\rvert=1,\\[0.25em]
&\quad 0<u<2,\ 0<v<1,\\[0.25em]
&\quad v<u,\ 0<u-v<1
\end{aligned}
$$

</div>

則 $U=X_1+X_2$ 之 marginal pdf 為
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
f_{\sssig U}(u)=\left\lbrace
\begin{array}{c@{\quad}l}
\displaystyle\int_{0}^{u}f_{\sssig UV}(u,v)\,dv=\int_{0}^{u}1\,dv=u, &\ 0<u<1\\[1.2em]
\displaystyle\int_{u-1}^{1}f_{\sssig UV}(u,v)\,dv=\int_{u-1}^{1}1\,dv=2-u, &\ 1\leqslant u<2
\end{array}
\right.
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile">

<div class="topic-cases topic-cases--stack">
  <div class="topic-cases__lhs">$f_{\sssig U}(u)=$</div>
  <div class="topic-cases__brace" aria-hidden="true">
    <svg viewBox="0 0 12 12" preserveAspectRatio="none"><path d="M 11 0.8 C 7.6 0.8 6 2.4 6 5.2 L 6 12" vector-effect="non-scaling-stroke"/></svg>
    <span class="topic-cases__brace-bar"></span>
    <svg viewBox="0 0 12 12" preserveAspectRatio="none"><path d="M 6 0 L 6 3.4 C 6 5 4.6 6 1 6 C 4.6 6 6 7 6 8.6 L 6 12" vector-effect="non-scaling-stroke"/></svg>
    <span class="topic-cases__brace-bar"></span>
    <svg viewBox="0 0 12 12" preserveAspectRatio="none"><path d="M 6 0 L 6 6.8 C 6 9.6 7.6 11.2 11 11.2" vector-effect="non-scaling-stroke"/></svg>
  </div>
  <div class="topic-cases__rows">
    <div class="topic-cases__val">$\displaystyle\int_{0}^{u}f_{\sssig UV}(u,v)\,dv=\int_{0}^{u}1\,dv=u,$</div>
    <div class="topic-cases__cond">$0<u<1$</div>
    <div class="topic-cases__val">$\displaystyle\int_{u-1}^{1}f_{\sssig UV}(u,v)\,dv=\int_{u-1}^{1}1\,dv=2-u,$</div>
    <div class="topic-cases__cond">$1\leqslant u<2$</div>
  </div>
</div>

</div>

<div class="topic-box topic-box--note" markdown="1">
<div class="topic-box__label">Note</div>

求取 $(U,V)$ 的聯合值域時，可先畫出 $(X\_1,X\_2)$ 的原始值域再作座標轉換。轉換前 $(X\_1,X\_2)$ 的值域如下

<figure id="fig-transform-original-range" class="topic-figure topic-figure--medium">
  <img src="/images/lecture-notes/transform-original-range.svg" alt="平面上一個正方形以淡紅色填滿，它的左邊與下邊就是兩條帶箭頭的座標軸，上邊與右邊各以一條實線描出。橫軸右端標 x 下標 1，縱軸上端標 x 下標 2。原點下方標 0，橫軸上正方形右邊所在之處標 1，縱軸上正方形上邊所在之處標 1。全圖只有這一個正方形，沒有任何斜線。">
  <figcaption><span class="topic-figure__label">Fig. 3.21.</span> 轉換之前 $X_1$ 與 $X_2$ 的聯合值域，是兩軸上 $0$ 與 $1$ 之間所圍出的正方形，圖中填色的部分即此值域。</figcaption>
</figure>

令 $U=X\_1+X\_2$ 及 <span class="text-nowrap">$V=X_1$，</span>可將對應邊界標示並轉換至 $(v,u)$ 座標系，繪製圖形如下

<figure id="fig-transform-uv-range" class="topic-figure topic-figure--medium">
  <img src="/images/lecture-notes/transform-uv-range.svg" alt="上下兩個面板，中間是一個朝下的雙線箭號，箭號右方寫著 u 等於 x 下標 1 加 x 下標 2、v 等於 x 下標 1。上面板是轉換之前的平面，橫軸右端標 x 下標 1 等於 v，縱軸上端標 x 下標 2，兩軸各標 0 與 1；淡紅色填滿的正方形即聯合值域，上邊與右邊以實線描出。正方形內有一條由左上角連到右下角的虛線，正方形的左下角之外與右上角之外各有一條與該虛線平行的實線，分別標 u 等於 x 下標 1 加 x 下標 2 等於 0 與 u 等於 x 下標 1 加 x 下標 2 等於 2。下面板是轉換之後的平面，橫軸標 v 並標出 0 與 1，縱軸標 u 並標出 1 與 2；淡紅色填滿的是一個向右上傾斜的平行四邊形，四個頂點依序落在原點、橫一縱一、橫一縱二與橫零縱一。平行四邊形的兩條斜邊各以實線向兩端延長，右上那條標 v 等於 u 減 1，左下那條標 v 等於 u，平行四邊形的右邊亦以實線畫出。另有三條虛線，兩條分別自縱軸的 1 與 2 向右畫到平行四邊形，一條自橫軸的 1 向上畫到平行四邊形的下方頂點。">
  <figcaption><span class="topic-figure__label">Fig. 3.22.</span> 上面板是轉換之前的 $(x_1,x_2)$ 平面，正方形值域上畫出 $u=x_1+x_2$ 等於 <span class="text-nowrap">$0$、</span>$1$ 與 $2$ 的三條線，中間那條是虛線。下面板是轉換之後的 $(v,u)$ 平面，值域成為 $v=u$ 與 $v=u-1$ 兩條線之間、$v$ 由 $0$ 到 $1$ 的平行四邊形。兩個面板取同一個單位長，正方形的邊與平行四邊形的邊因此可以直接比對。</figcaption>
</figure>

由平行四邊形區域即可定出固定 $u$ 時 $v$ 的積分上下限 (在 $u=1$ 處分段)，進而求得 $U$ 的邊際分配。

</div>

**cdf 法**
{: .topic-paren-cont}

令 <span class="text-nowrap">$U=X_1+X_2$，</span>並考慮 $U$ 的 cdf，我們有
{: .topic-paren-cont}

$$
F_{\sssig U}(u)=\mathbb{P}(U\leqslant u)
$$

又 $U\leqslant u$ 依照 $u$ 的範圍不同，可能有兩種情形
{: .topic-paren-cont}

<figure id="fig-sum-range-two-cases" class="topic-figure topic-figure--wide">
  <img src="/images/lecture-notes/sum-range-two-cases.svg" alt="上下兩個面板各畫一個相同的正方形，正方形的上邊與右邊以實線描出，左邊與下邊落在兩條帶箭頭的座標軸上。兩個面板的橫軸右端都標 x 下標 1，縱軸上端都標 x 下標 2，原點下方都標 0，橫軸與縱軸上也各標一個 1。上面板有一條由左上往右下的實線切過正方形的左下角，該線的左上端標 u 等於 x 下標 1 加 x 下標 2，實線與兩軸所圍成的三角形以淡紅色填滿，面板下方標 0 小於 u 小於 1。下面板的實線與上面板平行但位置較高，改為切過正方形的右上角，該線的右下端標 u 等於 x 下標 1 加 x 下標 2，填色的範圍成為整個正方形扣掉右上角的三角形，面板下方標 1 小於等於 u 小於 2。">
  <figcaption><span class="topic-figure__label">Fig. 3.23.</span> 兩個面板畫的都是 $U\leqslant u$ 在 $(x_1,x_2)$ 平面上所涵蓋的範圍。上面板取 <span class="text-nowrap">$0<u<1$，</span>界線 $u=x_1+x_2$ 與兩軸圍成一個三角形；下面板取 <span class="text-nowrap">$1\leqslant u<2$，</span>界線已越過正方形，涵蓋的範圍成為正方形扣掉右上角的三角形，兩段的積分因而要分開處理。</figcaption>
</figure>

依照 $0<u<1$ 與 <span class="text-nowrap">$1\leqslant u<2$，</span>我們分列如下
{: .topic-paren-cont}

[$0<u<1$]
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
\begin{aligned}
F_{\sssig U}(u)&=\mathbb{P}(U\leqslant u)=\int^{u}_{0}\int_{0}^{u-x_2}f_{\sssig X_1X_2}(x_1,x_2)\,dx_1\,dx_2\\[0.45em]
&=\int_{0}^{u}\int_{0}^{u-x_2}1\,dx_1\,dx_2=\int_{0}^{u}(u-x_2)\,dx_2\\[0.45em]
&=\left[ux_2-\frac{1}{2}x_2^{2}\right]^{u}_{0}=\frac{u^{2}}{2},\ \ 0<u<1
\end{aligned}
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{aligned}
F_{\sssig U}(u)&=\mathbb{P}(U\leqslant u)\\[0.45em]
&=\int^{u}_{0}\int_{0}^{u-x_2}f_{\sssig X_1X_2}(x_1,x_2)\,dx_1\,dx_2\\[0.45em]
&=\int_{0}^{u}\int_{0}^{u-x_2}1\,dx_1\,dx_2\\[0.45em]
&=\int_{0}^{u}(u-x_2)\,dx_2\\[0.45em]
&=\left[ux_2-\frac{1}{2}x_2^{2}\right]^{u}_{0}=\frac{u^{2}}{2},\\[0.25em]
&\quad 0<u<1
\end{aligned}
$$

</div>

[$1\leqslant u<2$]
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
\begin{aligned}
F_{\sssig U}(u)&=\mathbb{P}(U\leqslant u)=1-\mathbb{P}(U>u)=1-\int_{u-1}^{1}\int_{u-x_2}^{1}f_{\sssig X_1X_2}(x_1,x_2)\,dx_1\,dx_2\\[0.45em]
&=1-\int_{u-1}^{1}\int_{u-x_2}^{1}1\,dx_1\,dx_2=1-\int_{u-1}^{1}(1-u+x_2)\,dx_2\\[0.45em]
&=1-\left[x_2-ux_2+\frac{1}{2}x_2^{2}\right]^{1}_{u-1}=-\frac{1}{2}u^{2}+2u-1,\ \ 1\leqslant u<2
\end{aligned}
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{aligned}
F_{\sssig U}(u)&=\mathbb{P}(U\leqslant u)=1-\mathbb{P}(U>u)\\[0.45em]
&=1-\int_{u-1}^{1}\int_{u-x_2}^{1}f_{\sssig X_1X_2}(x_1,x_2)\,dx_1\,dx_2\\[0.45em]
&=1-\int_{u-1}^{1}\int_{u-x_2}^{1}1\,dx_1\,dx_2\\[0.45em]
&=1-\int_{u-1}^{1}(1-u+x_2)\,dx_2\\[0.45em]
&=1-\left[x_2-ux_2+\frac{1}{2}x_2^{2}\right]^{1}_{u-1}\\[0.45em]
&=-\frac{1}{2}u^{2}+2u-1,\ \ 1\leqslant u<2
\end{aligned}
$$

</div>

合併此二種情況，可得
{: .topic-paren-cont}

$$
F_{\sssig U}(u)=\left\lbrace
\begin{array}{cl}
0, &\ u\leqslant0\\[0.4em]
\dfrac{u^{2}}{2}, &\ 0<u<1\\[0.7em]
-\dfrac{1}{2}u^{2}+2u-1, &\ 1\leqslant u<2\\[0.7em]
1, &\ u\geqslant2
\end{array}
\right.
$$

經由微分可以得到 $U$ 之 pdf 為
{: .topic-paren-cont}

$$
f_{\sssig U}(u)=\frac{d\,F_{\sssig U}(u)}{d\,u}=\left\lbrace
\begin{array}{cl}
u, &\ 0<u<1\\[0.4em]
2-u, &\ 1\leqslant u<2
\end{array}
\right.
$$

(2) 首先令 $W_i=-2\ln X_i,$ <span class="text-nowrap">$i=1,2,\ldots,n$，</span>則 <span class="text-nowrap">$Y=\sum_{i=1}^{n}W_i$，</span>並且有
{: .topic-paren-item}

$$
X_i=e^{\frac{-W_i}{2}}\qquad\therefore\, \mathbf{J}=\frac{d\,x_i}{d\,w_i}=-\frac{1}{2}e^{-\frac{\,w_i\,}{2}}
$$

又由於 $X_i\overset{\mathrm{iid}}{\sim}$ [$\mathcal{U}(0,1)$](/lecture-notes/uniform-distribution-integral-transform/#def-uniform-distribution) 成立，由 Jacobian 法可知
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
f_{\sssig W_i}(w_i)=f_{\sssig X_i}\bigl(e^{\frac{\,-w_i\,}{2}}\bigr)\lvert\mathbf{J}\rvert=1\times\biggl\lvert-\frac{1}{2}e^{-\frac{\,w_i\,}{2}}\biggr\rvert=\frac{1}{2}e^{-\frac{\,w_i\,}{2}},\ \ w_i>0
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{aligned}
f_{\sssig W_i}(w_i)&=f_{\sssig X_i}\bigl(e^{\frac{\,-w_i\,}{2}}\bigr)\lvert\mathbf{J}\rvert\\[0.45em]
&=1\times\biggl\lvert-\frac{1}{2}e^{-\frac{\,w_i\,}{2}}\biggr\rvert\\[0.45em]
&=\frac{1}{2}e^{-\frac{\,w_i\,}{2}},\ \ w_i>0
\end{aligned}
$$

</div>

此即 $W_i\overset{\mathrm{iid}}{\sim}$ [$\mathrm{Exp}(\beta=2)$](/lecture-notes/gamma-function-exponential-distribution/#def-exponential-distribution) 成立，則由[伽瑪分配](/lecture-notes/gamma-distribution/#def-gamma-distribution)的可加性可知
{: .topic-paren-cont}

$$
Y=\sum_{i=1}^{n}W_i\sim\mathrm{Gamma}(\alpha=n,\beta=2)
$$

則我們有
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
f_{\sssig Y}(y)=\frac{1}{\,2^{n}\Gamma(n)\,}y^{n-1}e^{\frac{-y}{2}},\ \ y>0,\ \ \ \ \mathbb{E}(Y)=n\times2=2n,\ \ \ \mathrm{Var}(Y)=n\times2^{2}=4n
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{gathered}
f_{\sssig Y}(y)=\frac{1}{\,2^{n}\Gamma(n)\,}y^{n-1}e^{\frac{-y}{2}},\ \ y>0,\\[0.55em]
\mathbb{E}(Y)=n\times2=2n,\\[0.55em]
\mathrm{Var}(Y)=n\times2^{2}=4n
\end{gathered}
$$

</div>

(3) 由於 <span class="text-nowrap">$X_i\overset{\mathrm{iid}}{\sim}\mathcal{U}(0,1)$，</span>則可知 $F_{\sssig X_i}(x_i)=x_i,$ $0\leqslant x_i\leqslant1$ 及
{: .topic-paren-item}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
\begin{aligned}
F_{\sssig X_{\sssig (n)}}(x)&=\mathbb{P}(X_{\sssig (n)}\leqslant x)=\mathbb{P}(X_1\leqslant x,\ldots,X_n\leqslant x)\\[0.45em]
&=\mathbb{P}(X_1\leqslant x)\,\mathbb{P}(X_2\leqslant x)\cdots\mathbb{P}(X_n\leqslant x) &&\bigl[\ \because X_1,\ldots,X_n\ \text{獨立}\ \bigr]\\[0.45em]
&=F_{\sssig X_1}(x)\,F_{\sssig X_2}(x)\cdots F_{\sssig X_n}(x)=\bigl[F_{\sssig X_1}(x)\bigr]^{n} &&\bigl[\ \because X_1,\ldots,X_n\ \text{同分配}\ \bigr]\\[0.45em]
&=\left\lbrace
\begin{array}{c@{\quad}l}
0, &\ x<0\\[0.3em]
x^{n}, &\ 0\leqslant x<1\\[0.3em]
1, &\ x\geqslant1
\end{array}
\right.
\end{aligned}
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{aligned}
F_{\sssig X_{\sssig (n)}}(x)&=\mathbb{P}(X_{\sssig (n)}\leqslant x)\\[0.45em]
&=\mathbb{P}(X_1\leqslant x,\ldots,X_n\leqslant x)\\[0.45em]
&=\mathbb{P}(X_1\leqslant x)\,\mathbb{P}(X_2\leqslant x)\cdots\mathbb{P}(X_n\leqslant x)\\[0.25em]
&\quad \bigl[\ \because X_1,\ldots,X_n\ \text{獨立}\ \bigr]\\[0.45em]
&=F_{\sssig X_1}(x)\,F_{\sssig X_2}(x)\cdots F_{\sssig X_n}(x)\\[0.25em]
&=\bigl[F_{\sssig X_1}(x)\bigr]^{n}\\[0.25em]
&\quad \bigl[\ \because X_1,\ldots,X_n\ \text{同分配}\ \bigr]\\[0.45em]
&=\left\lbrace
\begin{array}{c@{}l}
0, &\ x<0\\[0.3em]
x^{n}, &\ 0\leqslant x<1\\[0.3em]
1, &\ x\geqslant1
\end{array}
\right.
\end{aligned}
$$

</div>

則我們有
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
f_{\sssig X_{\sssig (n)}}(x)=\frac{d\,F_{\sssig X_{\sssig (n)}}(x)}{d\,x}=nx^{n-1},\ 0<x<1
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\begin{aligned}
f_{\sssig X_{\sssig (n)}}(x)&=\frac{d\,F_{\sssig X_{\sssig (n)}}(x)}{d\,x}\\[0.45em]
&=nx^{n-1},\ 0<x<1
\end{aligned}
$$

</div>

此即
{: .topic-paren-cont}

$$
X_{\sssig (n)}\sim\mathrm{Beta}(a=n,b=1)
$$

故
{: .topic-paren-cont}

<div class="topic-math-layout topic-math-layout--desktop" markdown="1">

$$
\mathbb{E}(X_{\sssig (n)})=\frac{n}{\,n+1\,},\ \ \mathrm{Var}(X_{\sssig (n)})=\frac{n\times1}{\,(n+1+1)(n+1)^{2}\,}=\frac{n}{\,(n+2)(n+1)^{2}\,}
$$

</div>
<div class="topic-math-layout topic-math-layout--mobile" markdown="1">

$$
\mathbb{E}(X_{\sssig (n)})=\frac{n}{\,n+1\,}
$$

$$
\begin{aligned}
\mathrm{Var}(X_{\sssig (n)})&=\frac{n\times1}{\,(n+1+1)(n+1)^{2}\,}\\[0.35em]
&=\frac{n}{\,(n+2)(n+1)^{2}\,}
\end{aligned}
$$

</div>

</div>

<div class="topic-box topic-box--note" markdown="1">
<div class="topic-box__label">Note</div>

將一組樣本「依大小排序」本身即為多對多的函數轉換，而第 (3) 小題「取排序後最大者」則屬多轉一的轉換。排序後的樣本在統計學中稱為[順序統計量](/lecture-notes/order-statistics/#def-order-stat) <span lang="en">(order statistics)</span>，[下一篇](/lecture-notes/order-statistics/)將系統介紹其定義與相關性質。

</div>

## 本篇小結

[Example 3.57](#ex-independent-mgf-difference) 把 mgf 法與 Jacobian 法接在同一道題裡。前半只用到獨立時 mgf 相乘這一點，$M_{\sssig U}(t)$ $=$ $M_{\sssig X}(3t)\,M_{\sssig Y}(2t)$ 化簡之後是 <span class="text-nowrap">$(1-6t)^{-5}$，</span>由唯一性即知 $U$ $=$ $3X+2Y$ 服從 <span class="text-nowrap">$\mathrm{Gamma}(\alpha=5,\beta=6)$。</span>後半要求的是 $V$ 的期望值與變異數，而 $V$ 並不是線性組合，[Theorem 3.23](/lecture-notes/mgf-method-transformations/#thm-mgf-two-to-one) 用不上，作法改為由唯一性回推 $X$ 與 $Y$ 的 pdf，寫出聯合 pdf 之後再以 Jacobian 法轉到 $(U,V)$ 上；轉換後的聯合 pdf 恰好拆成一個只含 $u$ 的因式與一個只含 $v$ 的因式，因此 $U$ 與 $V$ 獨立，而 $V$ 服從 [$\mathrm{Beta}(a=2,b=3)$](/lecture-notes/beta-function-and-distribution/#def-beta-distribution) 這個分配，故可得其期望值與變異數分別為 $\frac{2}{5}$ 與 <span class="text-nowrap">$\frac{1}{25}$。</span>

[Example 3.58](#ex-random-sample-mgf-mean) 是線性組合的一個特例。樣本平均也是一種針對樣本的線性組合，只是每個樣本的權重同為 <span class="text-nowrap">$\frac{1}{n}$，</span>因此把 $\frac{t}{n}$ 代入每一項的 mgf 再相乘即可，所得的 $e^{\mu t+\frac{\sigma^{2}}{n}\frac{t^{2}}{2}}$ 仍是常態分配的 mgf，只是變異數縮成 <span class="text-nowrap">$\frac{\sigma^{2}}{n}$。</span>獨立常態 (或聯合常態) 隨機變數經非退化線性組合後仍服從常態分配，這是常態分配特有的仿射變換性質。

[Example 3.59](#ex-independent-mgf-linear) 的三個小題各走一條路。第一小題求兩個獨立均勻變數之和的 pdf，Jacobian 法補上 $V=X_1$ 這個輔助變數以湊足維度，轉換後再把 $V$ 積分掉，積分的上下限依 $u$ 落在 $0<u<1$ 或 $1\leqslant u<2$ 而不同；cdf 法則不必補變數，直接把 $\lbrace U\leqslant u\rbrace$ 畫在 $(x_1,x_2)$ 平面上求面積，同樣分成兩段，微分之後得到同一個三角形密度。第二小題先對每一項作 $W_i=-2\ln X_i$ 的轉換得到 <span class="text-nowrap">$\mathrm{Exp}(\beta=2)$，</span>再由伽瑪分配的可加性得到 <span class="text-nowrap">$\mathrm{Gamma}(\alpha=n,\beta=2)$。</span>第三小題則利用最大值的事件可以拆成 $n$ 個獨立事件的交集這一點，直接由 cdf 相乘得到 $F_{\sssig X_1}(x)$ 的 $n$ 次方，微分之後即 <span class="text-nowrap">$\mathrm{Beta}(a=n,b=1)$。</span>

第一小題的三張圖說明的是同一件事的兩種看法。Jacobian 法的那兩張把單位正方形依 $u=x_1+x_2$ 與 $v=x_1$ 重新畫成 $(v,u)$ 平面上的平行四邊形，$U$ 與 $V$ 的聯合值域一目瞭然；cdf 法的那一張則留在原座標系上，$0<u<1$ 時所求區域是一個三角形，$1\leqslant u<2$ 時改成整個正方形扣掉右上角的三角形，這正是求 $\mathbb{P}(U>u)$ 反而比較好算的原因。

[下一篇](/lecture-notes/order-statistics/)正式給出順序統計量的定義，並以三道例題處理順序統計量的聯合 pdf 與相關的機率計算。

## 參考文獻與延伸閱讀

- 黃文璋，2010，《機率論》，二版，華泰文化。
- Sheldon Ross. 2019. *A First Course in Probability*. 10th ed. Pearson.
- Robert V. Hogg, Joseph W. McKean, and Allen T. Craig. 2019. *Introduction to Mathematical Statistics*. 8th ed. Pearson.
- George Casella and Roger L. Berger. 2002. *Statistical Inference*. 2nd ed. Duxbury.
