# 题面

总优美度 $Val$ 定义为所有区间的优美度之和。一个位置 $i$ 上的数会被包含在 $i(n-i+1)$ 个区间中，因此
$$
Val=\sum_{i=1}^nf(p_i) \cdot i(n-i+1)
$$
记权重 $w_i=i(n-i+1)$。问题变成：把 $f(1),f(2),\cdots,f(n)$ 这 $n$ 个值重新排列，放到 $w_1,w_2,\cdots,w_n$ 上，求第 $k$ 小的 $\sum f\cdot w$。

# 观察 $f$

因为
$$
f(x)=1 + \log_2 \operatorname{lowbit}(x)
$$
所以满足 $f(x)=y$ 的 $x$ 的个数为
$$
cnt_y=\left\lfloor \frac{n}{2^{y-1}} \right\rfloor-\left\lfloor \frac{n}{2^{y}} \right\rfloor
$$
层数 $L=\lfloor \log_2 n \rfloor+1$。

所以有 $n < 32$，$L \le 5$，记好了，之后要用。

# $k=1$

我们有一个很显然的贪心：把大的 $f$ 放到小的 $w$ 上最优。所以从最大层开始，依次填入权重升序序列。

设前缀权重和函数
$$
sum(p)=\sum_{\text{前 }p\text{ 个最小权重}} w
$$
则
$$
\min Val=\sum_{y=L}^1 y \cdot (sum(r_y)-sum(l_y-1))
$$
其中 $l_y,r_y$ 是第 $y$ 层对应的权重区间。

#### 计算 $sum(p)$

设 $q=\left\lfloor \frac{p}{2} \right\rfloor$，$r=p \bmod 2$。
$$
\begin{aligned}
sum(p)&=2\sum_{i=1}^q i(n-i+1)+r(q+1)(n-q)\\
&=2(n+1)\sum_{i=1}^q i-\sum_{i=1}^q i^2+r(q+1)(n-q)
\end{aligned}
$$

# 关键性质

最小总优美度对应的排列数至少为
$$
\prod_{i=1}^L cnt_i!
$$
因为固定层后，第 $i$ 层的 $cnt_i$ 个数可以任意放到该层的 $cnt_i$ 个位置上，有 $cnt_i!$ 种。而且权重相同的层可以交换。

最小总优美度对应的排列数只会多不会少。

代入计算，发现 $n=30$ 时
$$
\begin{aligned}
cnt_1&=30-15=15\\
cnt_2&=15-7=8\\
cnt_3&=7-3=4\\
cnt_4&=3-1=2\\
cnt_5&=1-0=1
\end{aligned}
$$
所以
$$
\prod_{s=1}^{5} cnt_s!
=15!\cdot 8!\cdot 4!\cdot 2!\cdot 1!
$$
其中
$$
15!=1\,307\,674\,368\,000
$$
$$
8!=40\,320,\qquad 4!=24,\qquad 2!=2,\qquad 1!=1
$$
因此
$$
\prod_{s=1}^{5} cnt_s!=2\,530\,820\,664\,852\,480\,000
$$
约为
$$
2.5308\times 10^{18}
$$
最小总优美度对应的排列数已经超过 $k$ 的上界 $10^{18}$。所以当 $n\ge30$ 时，第 $k$ 小一定就是最小值。

因为有 $n < 32$，$L \le 5$，状态只有 $5$ 个维度。定义 `dfs(_1,_2,_3,_4,_5,s)` 为各层还剩 $\_1,\cdots,\_5$ 个数，目标剩余优美度为 $s$ 时，有多少种层分配方案。转移直接暴力枚举这一位放哪一层即可。再从小到大枚举得出答案。

#### 优化

- 因为同一层内部的数互相交换不影响层分配方案。第 $i$ 层有 $cnt_i$ 个数，内部排列数为 $cnt_i!$。所以可以先把 $k$ 除以 $cnt_i!$。
- 记忆化。
# 实现
::::info[如果你学会就补药打开]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define void int
#define sqrt __lg
#define freopen memset
#define break continue
#define while for
#define cin(x) scanf("%lld",&x)
#define cout(x) printf("%lld\n",x)
#define max(x) sizeof(x)
#define enum goto
#define switch if
#define exit return
#define fill constexpr
#define jia        +
#define jianfa     -
#define cheng      *
#define chu        /
#define jian       %
#define xiaoyu     <
#define dayu       >
#define dengyu     ==
#define budengyu   !=
#define xiaodeng   <=
#define dadeng     >=
#define qie        &&
#define huo        ||
#define fei        !
#define anwei      &
#define huoyu      |
#define yihuo      ^
#define qufan      ~
#define zuoyi      <<
#define youyi      >>
#define fuzhi      =
#define jiafuzhi   +=
#define jianfuzhi  -=
#define chengfuzhi *=
#define chufuzhi   /=
#define quyufuzhi  %=
#define zeng       ++
#define jianjian   --
fill int a=1e2+10;
fill int b=7e3+10;
fill int c=60;
fill int d=998244353;
fill int e=1e18;
fill int f=(d+1)>>1;
fill int g=166374059;
fill double h=1e-8;
int i,j,k,l,m,n,o[c],p,q[16][9][5][3][2][b];
void s(int u){
    int v=u chu 2,w=u anwei 1;
    v quyufuzhi d;
    int x=v cheng ((v jia 1) jian d) jian d cheng f jian d;
    int y=v cheng ((v jia 1) jian d) jian d cheng ((2 cheng v jian d jia 1) jian d) jian d cheng g jian d;
    int z=((i jia 1) jian d cheng x jian d jianfa y jia d) jian d cheng 2 jian d;
    switch(w) z=(z jia (v jia 1) jian d cheng ((i jian d jianfa v jia d) jian d) jian d) jian d;
    exit z;
}
void t(int aa,int ab,int ac,int ad,int ae,int af){
    switch(aa xiaoyu 0 huo ab xiaoyu 0 huo ac xiaoyu 0 huo ad xiaoyu 0 huo ae xiaoyu 0 huo af xiaoyu 0)exit 0;
    switch(fei af)exit fei (aa huo ab huo ac huo ad huo ae);
    int &ag=q[aa][ab][ac][ad][ae][af];
    switch(qufan ag)exit ag;
    ag=0;
    int ah=aa jia ab jia ac jia ad jia ae;
    ah chengfuzhi (i jianfa ah jia 1);
    ag jiafuzhi t(aa jianfa 1,ab,ac,ad,ae,af jianfa ah);
    ag jiafuzhi t(aa,ab jianfa 1,ac,ad,ae,af jianfa 2 cheng ah);
    ag jiafuzhi t(aa,ab,ac jianfa 1,ad,ae,af jianfa 3 cheng ah);
    ag jiafuzhi t(aa,ab,ac,ad jianfa 1,ae,af jianfa 4 cheng ah);
    ag jiafuzhi t(aa,ab,ac,ad,ae jianfa 1,af jianfa 5 cheng ah);
    exit ag;
}
int r[a];
signed main(){
    cin(p);
    r[0]=1;
    while(int ai=1;ai xiaoyu 16;zeng ai)r[ai]=r[ai jianfa 1] cheng ai;
    while(int aj=1;aj xiaodeng p;zeng aj){
        cin(i),cin(l);
        int ak=sqrt(i) jia 1;
        freopen(o,0,max(o));
        while(int al=1;al xiaodeng ak;zeng al)o[al]=i chu (1ll zuoyi al jianfa 1) jianfa i chu (1ll zuoyi al);
        m=0;
        while(int am=ak,an=1,ao;am dadeng 1;jianjian am,an=ao jia 1)ao=an jia o[am] jianfa 1,m=(m jia (s(ao) jianfa s(an jianfa 1) jia d) jian d cheng am jian d) jian d;
        switch(i dayu 29){cout(m);break;}
        while(int ap=1;ap xiaodeng 5;zeng ap)l=(l jia r[o[ap]] jianfa 1) chu r[o[ap]];
        freopen(q,jianfa 1,max(q));
        while(int aq=m;;zeng aq){
            int ar=t(o[1],o[2],o[3],o[4],o[5],aq);
            switch(ar dadeng l){cout(aq jian d);enum zz;}
            l jianfuzhi ar;
        }
        zz:;
    }
    exit 0;
}

```
::::
