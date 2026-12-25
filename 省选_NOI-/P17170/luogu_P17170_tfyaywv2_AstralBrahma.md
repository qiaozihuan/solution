## 题意简述

给定一个 $n\times m$ 的目标矩阵 $A$。初始矩阵中的所有元素均为 $0$，我们可以进行以下操作：

* 选择第 $i$ 行以及一个 $0\le x\le R_i$，将这一行中的所有元素异或上 $x$。
* 选择第 $j$ 列以及一个 $0\le x\le C_j$，将这一列中的所有元素异或上 $x$。

要求将初始矩阵变成目标矩阵 $A$，并求最少操作次数。若无法做到，输出 $-1$。

---

我们记：

* 第 $i$ 行所有操作的异或和为 $r_i$。
* 第 $j$ 列所有操作的异或和为 $c_j$。

因为异或满足交换律和结合律，所以操作的先后顺序并不重要。位置 $(i,j)$ 最终的值一定为 $r_i\oplus c_j$。因此，我们需要满足 $r_i\oplus c_j=a_{i,j}$。需要注意的是，这里只是将某一行的所有操作抽象成最终异或值 $r_i$，并不代表这个值一定能用一次操作得到。

实现 $r_i$ 最少需要多少次操作，需要之后再计算。

---

我们钦定 $r_1=x$，那么对于第 $j$ 列，有 $r_1\oplus c_j=a_{1,j}$，所以有 $c_j=x\oplus a_{1,j}$，特别地，$c_1=x\oplus a_{1,1}$。对于第 $i$ 行，有 $r_i\oplus c_1=a_{i,1}$，代入 $c_1$，可以得到 $r_i=x\oplus a_{1,1}\oplus a_{i,1}$，因此，每一行和每一列最终需要产生的异或值都可以写成这样 $x\oplus k$ 的形式。

具体来说：

* 第 $i$ 行对应：$k=a_{i,1}\oplus a_{1,1},\qquad K=R_i$
* 第 $j$ 列对应：$k=a_{1,j},\qquad K=C_j$

这样，我们一共得到了 $n+m$ 个形如 $(k,K)$ 的限制。

---

虽然第一行和第一列可以确定所有 $r_i,c_j$，但这并不代表其他位置一定满足条件。将前面得到的式子代入，有：

$$
\begin{aligned}
r_i\oplus c_j
&=(x\oplus a_{1,1}\oplus a_{i,1})
\oplus(x\oplus a_{1,j})\\
&=a_{i,1}\oplus a_{1,j}\oplus a_{1,1}
\end{aligned}
$$

所以必须有：

$$
a_{i,j}=a_{i,1}\oplus a_{1,j}\oplus a_{1,1}
$$

如果存在某一个位置不满足这个式子，那么无论怎样操作都无法得到目标矩阵，直接输出 $-1$。反过来，如果所有位置都满足这个式子，那么对于任意一个 $x$，由前面公式构造出的 $r_i,c_j$ 都能满足 $r_i\oplus c_j=a_{i,j}$

接下来只需要考虑这些行列异或值是否能够在对应限制内实现，以及最少需要多少次操作。

---
现在我们单独考虑一个限制。

每次可以选择一个满足 $0\le z\le K$ 的数进行异或，我们希望最终异或结果为 $y$。设 $w(K)$ 表示 $K$ 的二进制位数，即对于 $K>0$，有：

$$2^{w(K)-1}\le K<2^{w(K)}$$

特殊地，定义 $w(0)=0$。考虑分情况讨论，显然对于 $y=0$ 的时候，不进行任何操作即可，所以需要 $0$ 次操作。对于 $0<y\le K$ 的时候，直接选择 $y$ 进行一次操作即可，所以需要 $1$ 次操作。对于 $K<y<2^{w(K)}$ 的时候，需要两次操作，我们简单的证明一下：

:::info[证明 $1$]
我们证明这种情况一定可以用两次操作完成。

选择两个数 $K$ 和 $K\oplus y$，显然有 $K\oplus(K\oplus y)=y$。因为 $K$ 和 $y$ 都小于 $2^{w(K)}$，并且二者的最高位均为 $1$，所以有 $K\oplus y<2^{w(K)-1}$。又因为 $2^{w(K)-1}\le K$，所以 $K\oplus y\le K$。

因此这两个操作数均不超过 $K$，两次操作一定可行。

:::

然后就是 $y\ge 2^{w(K)}$ 的情况，由于每次操作的数都小于 $2^{w(K)}$，这些数的异或结果同样不可能出现第 $w(K)$ 位及以上的二进制位，所以这种情况无论进行多少次操作都不可能得到。

综上：

$$
\operatorname{cost}_K(y)=
\begin{cases}
0&y=0\\
1&0<y\le K\\
2&K<y<2^{w(K)}\\
+\infty&y\ge 2^{w(K)}
\end{cases}
$$

注意到，只要一个值能够被得到，那么最多只需要两次操作。

---

对于一个对象 $(k,K)$，需要产生的异或值为 $y=x\oplus k$，它能够被产生的条件为 $x\oplus k<2^{w(K)}$。

这个条件意味着 $x\oplus k$ 在第 $w(K)$ 位及以上均为 $0$，也就是说，$x$ 和 $k$ 在第 $w(K)$ 位及以上完全相同，因此，$x$ 必须属于一个二进制对齐区间：

$$
\left[
\left\lfloor\frac{k}{2^{w(K)}}\right\rfloor2^{w(K)},
\left(\left\lfloor\frac{k}{2^{w(K)}}\right\rfloor+1\right)2^{w(K)}-1
\right]
$$

例如，若 $w(K)=3$，那么 $x$ 的最低 $3$ 位可以任意选择，但更高位必须与 $k$ 完全相同。

我们将所有 $n+m$ 个限制产生的区间取交集，得到 $[L,R]$。如果 $L>R$，则不存在任何可行的 $x$，答案为 $-1$。

---
在满足可行性的前提下，每个对象最多需要两次操作。

我们先假设所有 $n+m$ 个对象都需要两次操作，那么基准答案为 $2(n+m)$，对于一个对象 $(k,K)$，考虑分讨，当 $x\oplus k\le K$ 时，这个对象只需要一次操作，所以可以从基准答案中减去 $1$。当 $x\oplus k=0$ 时，也就是 $x=k$，这个对象不需要进行任何操作。由于它已经在 $x\oplus k\le K$ 中减去了一次，所以还可以再减去一次。

因此，对于一个确定的 $x$，总收益为：

$$
\sum [x\oplus k\le K]+\sum[x=k]
$$

最终答案就是：

$$
2(n+m)
-

\max_{x\in[L,R]}
\left(
\sum[x\oplus k\le K]
+
\sum[x=k]
\right)
$$

所以，现在我们需要解决的问题就是：

> 对于每个限制 $(k,K)$，给所有满足 $x\oplus k\le K$ 的位置加上 $1$，再给位置 $x=k$ 加上 $1$，最后求区间 $[L,R]$ 内的最大值。

为了方便操作，我们考虑将 $x\oplus k\le K$ 拆成 $O(\log V)$ 个区间。具体的，令 $y=x\oplus k$，那么条件变成 $0\le y\le K$。考虑将区间 $[0,K]$ 拆成 $O(\log V)$ 个二进制对齐区间。假设 $K$ 的某一个为 $1$ 的二进制位 $b$。

令 $y_0=\left\lfloor\frac{K}{2^{b+1}}\right\rfloor2^{b+1}$，那么可以取出一个长度为 $2^b$ 的区间 $[y_0,y_0+2^b-1]$。考虑将 $K$ 中所有为 $1$ 的二进制位对应的区间取出，再额外加入单点 $[K,K]$，就可以恰好覆盖整个区间 $[0,K]$。

例如 $K=6=(110)_2$，那么 $[0,6]=[0,3]\cup[4,5]\cup[6,6]$。

现在考虑一个二进制对齐区间 $[y_0,y_0+2^b-1]$，其中 $y_0$ 是 $2^b$ 的倍数。

当 $y$ 在这个区间内变化时：

* $y$ 的第 $b$ 位以下可以任意变化；
* $y$ 的第 $b$ 位及以上固定。

由于 $x=y\oplus k$，异或一个固定的 $k$ 只会重新排列低 $b$ 位，而高位仍然固定，所以得到的 $x$ 仍然构成一个长度为 $2^b$ 的连续区间，其左端点为：

$$
\left(
\left(\frac{y_0}{2^b}\right)
\oplus
\left\lfloor\frac{k}{2^b}\right\rfloor
\right)2^b
$$

记这个值为 $l$，那么对应的 $x$ 区间就是 $[l,l+2^b-1]$。因此，每个条件 $x\oplus k\le K$ 都可以拆成 $O(\log V)$ 个普通区间。

---

对于每个拆出来的区间 $[l,r]$，我们考虑加入两个差分事件，在位置 $l$ 加 $1$，在位置 $r+1$ 减 $1$。对于额外的零次操作条件，我们考虑 $x=k$，再将单点区间 $[k,k]$ 加入扫描线。由于我们只关心可行区间 $[L,R]$，所以每个区间都可以先与 $[L,R]$ 取交。

将所有事件按位置排序，依次扫描，维护当前位置被多少个区间覆盖，取最大值即可。

设值域上界为 $V<2^{30}$。

每个对象最多拆出 $\mathcal O(\log V)$ 个区间，因此事件总数为 $\mathcal O((n+m)\log V)$，总时间复杂度为 $\mathcal O\left(nm+(n+m)\log V\log((n+m)\log V)\right)$

:::info[Code]

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=5e4+5;
const int MAXE=4e6+5;
const int LIM=(1<<30)-1;

namespace FastIO{
	static const int S=1<<20;
	char buf[S],*p1=buf,*p2=buf;
	inline char gc(){
		if (p1==p2){
			p2=(p1=buf)+fread(buf,1,S,stdin);
			if (p1==p2)return EOF;
		}
		return *p1++;
	}
	template<typename T>
	inline bool read(T &x){
		x=0;T f=1;
		char ch=gc();
		if (ch==EOF)return 0;
		while (!isdigit(ch)){if (ch=='-')f=-1;ch=gc();}
		while (isdigit(ch))x=(x<<3)+(x<<1)+(ch-'0'),ch=gc();
		return x*=f,1;
	}
	char out[S];
	int top=0;
	inline void pc(char c){
		if (top==S)fwrite(out,1,S,stdout),top=0;
		out[top++]=c;
	}
	template<typename T>
	inline void write(T x){
		if (x==0)return pc('0'),void();
		if (x<0)pc('-'),x=-x;
		char s[50];int t=0;
		while (x)s[t++]=x%10+'0',x/=10;
		while (t--)pc(s[t]);
	}
	inline void flush(){fwrite(out,1,top,stdout),top=0;}
}

namespace Tool{inline int bit_len(int x){return x?32-__builtin_clz((unsigned)x):0;}}
struct Event{
    int x,v;
    friend bool operator < (const Event &a,const Event &b){return a.x<b.x;}
}e[MAXE];
namespace yixing{
    int n,m,ecnt;
    int R[MAXN],C[MAXN],fr[MAXN],fc[MAXN];
    int Lnow,Rnow;
    inline void add_event(int l,int r,int v){
        if(l<Lnow)l=Lnow;
        if(r>Rnow)r=Rnow;
        if(l>r)return;
        e[++ecnt]=(Event){l,v},e[++ecnt]=(Event){r+1,-v};
    }
    inline void add_block(int k,int y0,int b){
        int len=1<<b;
        int base=((y0>>b)^(k>>b))<<b;
        add_event(base,base+len-1,1);
    }
    inline void add_leq(int k,int K){
        for(int b=29;b>=0;b--){
            if((K>>b)&1){
                int y0=(K>>(b+1))<<(b+1);
                add_block(k,y0,b);
            }
        }
        add_block(k,K,0);
    }
    inline bool upd_limit(int k,int K){
        int w=Tool::bit_len(K);
        int len=1<<w;
        int l=(k/len)*len;
        int r=l+len-1;
        Lnow=max(Lnow,l);
        Rnow=min(Rnow,r);
        return Lnow<=Rnow;
    }
    inline int calc_max(){
        if(!ecnt)return 0;
        sort(e+1,e+ecnt+1);
        int cur=0,best=0;
        for(int i=1;i<=ecnt;){
            int x=e[i].x;
            while(i<=ecnt&&e[i].x==x){
                cur+=e[i].v;
                i++;
            }
            if(x<=Rnow)best=max(best,cur);
        }
        return best;
    }
    inline void Main(){
        using namespace FastIO;
        int T;read(T);
        while(T--){
            read(n),read(m);
            for(int i=1;i<=n;i++)read(R[i]);
            for(int j=1;j<=m;j++)read(C[j]);
            bool ok=true;
            for(int i=1;i<=n;i++){
                for(int j=1;j<=m;j++){
                    int x;read(x);
                    if(i==1)fr[j]=x;
                    if(j==1)fc[i]=x;
                    if(i>1&&j>1)if((fc[i]^fr[j]^fr[1])!=x)ok=false;
                }
            }
            if(!ok){write(-1),pc('\n');continue;}
            Lnow=0,Rnow=LIM;
            for(int i=1;i<=n&&ok;i++)ok&=upd_limit(fc[i]^fr[1],R[i]);
            for(int j=1;j<=m&&ok;j++)ok&=upd_limit(fr[j],C[j]);
            if(!ok){write(-1),pc('\n');continue;}
            ecnt=0;
            for(int i=1;i<=n;i++){
                int k=fc[i]^fr[1];
                add_leq(k,R[i]);
                add_event(k,k,1);
            }
            for(int j=1;j<=m;j++){
                int k=fr[j];
                add_leq(k,C[j]);
                add_event(k,k,1);
            }
            int mx=calc_max();
            write(2ll*(n+m)-mx),pc('\n');
        }
    }
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    yixing::Main();
    FastIO::flush();
    return 0;
}
```
:::
