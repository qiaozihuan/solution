后文中所有 $V$ 均代表 $a,x$ 的值域，也就是 $10^9$。

首先你要意识到操作 $2$ 和操作 $1$ 没有本质区别。因为按照这个定义，$x \oplus_1 x=0$，不影响结果。

我们考虑这个神秘的 $\oplus_1$ 到底在做什么。发现就是把 $x,y$ 均拆成一些位之和，然后在这种意义下做异或，再把异或得到的位加起来。其中这些位就是递归的时候第 $i$ 层用 $b_i$ 进制拆位。

然后考虑 $(x \oplus_1 y)-(x+y)$，发现若 $x$ 会被拆成 $x_1,x_2,\cdots,x_l$，则 $x_i$ 对其贡献在 $y$ 中也有这一位时为 $-x_i$，否则为 $x_i$，也就是说其贡献为 $x_i([y\ 中无\ x_i\ 这一位]-[y\ 中有\ x_i\ 这一位])$。

于是对于某个元素 $x$，其与所有其他元素的 $\oplus_1$ 结果之和为 $\left(\sum\limits_{a \in A}a\right)+\sum\limits_{x\ 中有\ v\ 这一位}v(({\small其他元素中不含}\ v\ {\small这一位的元素个数})-({\small其他元素中含}\ v\ {\small这一位的元素个数}))$。

然后含 $v$ 的可以直接在加入或删除 $x$ 时对 $x$ 中的所有位直接更新（这个时间复杂度看起来不对但下面会分析），不含 $v$ 的直接用 $|A|$ 减去含 $v$ 的。

于是我们写出（几乎就是代码的）伪代码，其中 `query` 中的 $S$ 就是 $A$ 的元素和，$T$ 就是 $|A|$，$\mathrm{ans}$ 就是维护的答案，$\mathrm{sz}_e$ 就是 $A$ 中在 $e$ 这一位为 $1$ 的元素数量（用 `unordered_map` 存，否则最终复杂度会退化为 $O(k+(n+q)\log(knq\log V)\log V)$，不过我没卡）：

```cpp
S,T,ans;
unordered_map sz;
void upd(w,e){
    v=sz[e],u=T-v;
    s+=(u-v)*e;
    sz[e]+=w;
}
void dfs(x,w,e){
    if(x==0) return;
    if(x==1){
        upd(w,e);
        return;
    }
    j=(满足 b[j]<=x 的最小 j);
    while(x>0){
        if(x%b[j]!=0) dfs(x%b[j],w,e);
        x/=b[j];
        e*=b[j];
    }
}
void query(op,x,w){
    if(op==2) w=-w;
    s=S;
    dfs(x,w,1);
    ans+=w*s;
    S+=w*x,T+=w;
}
```

记 $f(x)$ 为调用 `dfs(x,w,e)` **过程中**所有 `dfs` 调用中 `while` 循环**判断 `x>0` 成立**的次数之和。

我们来证明对于任意**正整数** $x$，都有 $f(x) \le g(x)=4\log_3(x+1)-2$。

使用数学归纳法。

$x=1$ 时 $f(x)=0<4\log_3 2-2=g(1)$，成立；\
$x=2$ 时 $f(x)=2=4\log_3 3-2=g(2)$，成立；\
若对于大于等于 $3$ 的正整数 $t$，有 $\forall 1 \le i \le t-1,f(i) \le g(i)$ 成立，下证 $x=i$ 时也成立：\
设 $c=\max\{b_j|b_j \le x\}$，分类讨论。
- 若 $c=2,x=3$，则 $f(x)=2<4\log_3 4-2=g(3)$，成立；
- 若 $c=2,x \ge 4$，则设正整数 $\alpha \ge 2$ 满足 $2^\alpha \le x<2^{\alpha+1}$，则 $f(x)=\alpha+1<4\log_3 2 \cdot \alpha-2<4\log_3(x+1)-2=g(x)$，成立；
- 若 $c=3$，则设正整数 $\alpha$ 满足 $3^\alpha \le x<3^{\alpha+1}$，且 $x=\sum\limits_{i=0}^\alpha u_i 3^i$，其中 $u_i \in \{0,1,2\}$ 且 $u_\alpha \neq 0$，则 $f(x)=\alpha+1+2\sum\limits_{i=0}^\alpha[u_i=2]$，记 $\beta=\sum\limits_{i=0}^\alpha[u_i=2]$，再次分类讨论：
  - 若 $\beta=\alpha+1$，则 $f(x)=3\alpha+3 \le 4\alpha+2=4\log_3(x+1)-2=g(x)$，成立；
  - 否则 $g(x)=4\log_3(x+1)-2 \ge 4\log_3(3^\alpha+\sum\limits_{i=0}^\beta 2 \cdot 3^i+1)-2=4\log_3(3^\alpha+3^\beta)-2$，右边的记为 $h(x)$：
    - 若 $\beta=\alpha$，则 $g(x) \ge h(x)=4\alpha+4\log_3 2-2>4\alpha \ge 3\alpha+1=f(x)$，成立；
    - 否则 $g(x) \ge h(x)>4\log_3(3^\alpha)-2=4\alpha-2 \ge 3\alpha-1 \ge \alpha+2\beta+1=f(x)$，成立。
- 否则 $c \ge 4$，设正整数 $\alpha$ 满足 $c^\alpha \le x<c^{\alpha+1}$，且 $x=pc+q$，其中 $p \in \mathbb{Z^+}$ 且 $q \in [0,c-1] \cap \mathbb{Z}$，于是 $f(x) \le f(p)+f(q)+2$。
  - 若 $q=0$，则由 $p(c-\sqrt 3)>\sqrt 3-1 \Rightarrow \frac{pc+1}{p+1}>\sqrt 3 \Rightarrow 4\log_3\left(\frac{pc+1}{p+1}\right)>2$ 得到 $f(x) \le f(p)+2 \le g(p)+2=4\log_3(p+1)<4\log_3(pc+1)-2=g(x)$，成立；
  - 否则 $q>0$，则 $f(x) \le f(p)+f(q)+2 \le g(p)+g(q)+2=(4\log_3(p+1)-2)+(4\log_3(q+1)-2)+2=4\log_3((p+1)(q+1))-2=4\log_3(p(q+1)+q+1)-2 \le 4\log_3(pc+q+1)-2=4\log_3(x+1)-2=g(x)$，成立。

综上所述，命题成立。

这里证明的比较精细（且 $g(x)$ 是 $f(x)$ 非常紧的上界，在所有 $x=3^\alpha-1$ 处取等），目的是证明这个做法常数很小，实际做题时看到`请相信自己做法的常数`然后直接取一个常数略大的 $g(x)$ 证明复杂度正确就够了。

于是每次修改至多调用 $O(\log V)$ 次 `dfs` 函数，时间复杂度 $O(\log k \log V)$，瓶颈在 `dfs` 中计算满足 $j>i$ 且 $b_j \le x$ 的最小 $j$。

注意答案要用 int128 来存，存得下的原因是容易证明 $x \oplus_1 y \le x+y$，于是 $\mathrm{ans} \le \begin{pmatrix}n+qw\\2\end{pmatrix} \cdot 2V<9.01 \times 10^{37}<1.7 \times 10^{38} \approx 2^{127}$。

时间复杂度 $O(k+(n+q) \log k \log V)$，空间复杂度 $O(k+(n+q) \log V)$，足够通过。

然后我构造了一些针对我能想得到的错解的 hack：
1. $b_i=C(k-i)+2$，其中 $C$ 为常数；
2. $b_i$ 中某个子序列 $b_{i_1},b_{i_2},\cdots,b_{i_l}$ 满足 $i_1=1$ 且 $b_{i_x}=b_{i_{x+1}}^2+i_{x+1}-i_x-1$，且 $\forall i_x<j<i_{x+1}$，均有 $b_j=b_{j-1}-1$；
3. $b_i$ 中某个子序列 $b_{i_1},b_{i_2},\cdots,b_{i_l}$ 满足 $i_1=1,b_{i_l}=3$ 且 $b_{i_x}=b_{i_{x+1}}^2$，且 $\forall i_x<j<i_{x+1}$，均有 $b_j=b_{j-1}-1$。

实际数据中 $op=2$ 的操作较少，因为如果多了，$A$ 中不同的数就会变少，容易被奇怪的做法卡过去。

欢迎给出比我的做法更优的解。由于我太菜目前无法找到优于该复杂度的解。

最后给出我的实现：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef __int128_t li;
inline void ot(li x){if(x>9) ot(x/10),putchar((x%10)^48);else putchar(x^48);}
int n,k,q,op,w,x,b[300009];
li s,S,ans,ANS;
ll u,v,T;
unordered_map<int,ll> sz;
void upd(int w,int e){v=sz[e],u=T-v,s+=(u-v)*(li)e,sz[e]+=w;}
void dfs(int x,int w,int e){
	if(x==1){upd(w,e);return;}
	int j=-*lower_bound(b+1,b+k+1,-x);
	while(x>0){
		if(x%j) dfs(x%j,w,e);
		x/=j,e*=j;
	}
}
void query(int x,int w){
	s=S;
	if(x) dfs(x,w,1);
	ans+=w*s,S+=w*(ll)x,T+=w;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>k>>q;
	for(int i=1;i<=k;++i) cin>>b[i],b[i]=-b[i];
	for(int i=0;i<n;++i) cin>>x,query(x,1);
	ANS=ans;
	while(q--) cin>>op>>w>>x,query(x,op==2?-w:w),ANS^=ans;
	ot(ANS);
	return 0;
}
```

吐槽一下，数据太难造了。我为了卡掉各种各样的错解写了十几个不同的 generator。

难度大约为绿。
