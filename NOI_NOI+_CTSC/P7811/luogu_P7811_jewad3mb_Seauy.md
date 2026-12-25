在 std 上改进可以略微提升复杂度。从题目的数据范围来看， 可以认为 $m=\Theta(n)$ 而值域 $V$ 比 $n$ 略小，所以本文复杂度分析的结果只与 $n,V$ 有关。

简述一下 [std](https://www.luogu.com.cn/article/wnpddm9p) 的做法：对于 $k\leq \sqrt{V}$ 的询问建 $O(\sqrt{V})$ 次线段树处理，对于 $k>\sqrt{V}$ 的询问，先按 $\sqrt{n}$ 分块然后散块暴力，由于

$$
\min_{i=l}^r \{a_i \bmod k\}=\min_{i=l}^r \Big\{\min_{k\mid d\leq a_i} \{a_i-d\} \Big\}=\min_{k\mid d}\Big\{ \min_{l\leq i\leq r,a_i\geq d} \{a_i\}-d \Big\}
$$

所以对于每个 $k$ 的倍数 $d$，我们都要查询出整块中所有大于等于 $d$ 的值最小值。考虑扫描线，将 $a_i$ 从大到小加入序列中，若大于等于 $d$ 的 $a_i$ 都被加入则查询一次。如果使用猫树 / ST 表维护整块则修改 $O(\sqrt{n})$ 查询 $O(1)$，总时间 $O(n(\sqrt{n}+\sqrt{V}))$，空间上，若 $O(\sqrt d)$ 地寻找每个 $d$ 的因子则为 $O(n+V)$，但这样常数太大所以 $O(V \log V)$ 地预处理出所有 $d$ 的因子，空间 $O(n+ V\log V)$（或者你不嫌麻烦可以只预处理出所有 $d$ 的质因子，枚举因子靠 DFS，则空间 $O(n+ V\log \log V)$）。

可以发现此时的复杂度瓶颈在序列分块上，如果我们分块不止 $1$ 层而是 $h$ 层会发生什么？设从高到低每层块长为 $S_1,S_2,\dots S_h$，则修改复杂度为

$$
O\Big(\frac{n}{S_1}+S_h+\sum_{i=2}^{h} \frac{S_{i-1}}{S_i}\Big)
$$

查询则为 $O(h)=O(1)$，我们令修改复杂度的每项都相等，则得到

$$
S_i=n^{1-\frac{i}{h+1}}
$$

修改就变成 $O(n^\frac{1}{h+1})$ 的了，同时散块暴力复杂度也为 $O(S_h)=O(n^\frac{1}{h+1})$。容易发现只要 $h$ 是常数总复杂度就能做到 $O(n^{1+\epsilon}+n\sqrt{V})$，意思是对于任意 $c>0$，他都可以比 $\Theta(n^{1+c}+n\sqrt{V})$ 快。

从实现情况上看，由于 $O(n\sqrt{V})$ 那部分常数是要乘 $\sqrt{h}$ 状物的所以取 $h=2$，然后你掐指一算发现 $\sqrt[3]{n}\approx w$，也就是说写起来跟[压位 Trie 做法](https://www.luogu.com.cn/article/tug07ty6)没啥区别，可以理解成把每层的猫树 / ST 表换成压位单调栈。

卡常方面，复杂度瓶颈变为 $O(n\sqrt{V})$ 次的区间最小值查询，所以要减少随机寻址与取 ``min`` 次数，这里推荐 $S_1=S_2=64,S_3=71$，这样最高层只会有一次查询，取 ``min`` 次数就只有三（最底层是暴力，不在瓶颈内）；可以把每个查询的信息、答案放在结构体里再塞进 $k$ 对应的 ``vector`` 里以减少随机寻址。每个查询需要做 $O(\sqrt{V})$ 次区间最小值查询，每次区间最小值查询需要做多次端点是否在相同块的判断，但判断的结果都一样，所以可以想办法参数化描述每次区间最小值查询的行为；其实可以舍弃根号分治的阈值，改成对于每个 $k$ 跑线段树和分块中较快的那个。

参考代码：

```cpp
#include<bits/stdc++.h>
#define ctz(x) (__builtin_ctzll(x))
using namespace std;

typedef unsigned long long ull;

const int MAXN=3e5,MAXV=1e5,S=71,INF=1e9,SIZE=(4226-2)+(66-2);

int Read()
{
	char c;
	while(!isdigit(c=getchar()));
	int res=c-'0';
	while(isdigit(c=getchar())) res=res*10+c-'0';
	return res;
}
void Print(int x)
{
	if(x<10) {putchar('0'+x);return;}
	int y=x/10; Print(y),putchar('0'+x-y*10);
}

int n,m,A[MAXN],ans[MAXN+5];
vector<int> buc[MAXV+5],fac[MAXV+5];
int sgt[2*MAXN];
int GetMin(int L,int R)
{
	int res=INF;
	for(L+=n+1,R+=n+2;L<R;L>>=1,R>>=1)
	{
		if(L&1) res=min(res,sgt[L]),++L;
		if(R&1) --R,res=min(res,sgt[R]);
	}
	return res;
}
int B[SIZE+5],C,D; ull stk[SIZE+5];
void Build()
{
	C=((n/S-2)|63)+1;
	for(int i=0;i<C;i++) B[i]=INF,stk[i]=1ull<<(i&63);
	D=((C-1)>>6)-2;
	for(int i=0;i<=D;i++) B[C+i]=INF,stk[C+i]=1ull<<(i&63);
}
void Modify(int x,int v)
{
	x=x/S-1;
	if(x<0 || x==n/S-1) return;
	B[x]=v; for(int i=x|63;i>=x;i--) stk[i]=((stk[i]>>(x&63)|1)<<(x&63));
	x=(x>>6)-1;
	if(x<0 || x==((n/S-2)>>6)-1) return;
	B[C+x]=v; for(int i=D;i>=x;i--) stk[C+i]=((stk[C+i]>>(x&63)|1)<<(x&63));
}
struct Triple {int a,b,c;};
struct msg
{
	int L,R,ID,minn;
	vector<Triple> ope;
}tmp;
vector<msg> Q[MAXV+5];
void GetIndex(msg &i)
{
	int L=i.L/S,R=i.R/S-2;
	if(L>R) return;
	int x=L>>6,y=R>>6;
	if(x==y) {i.ope.push_back(Triple{x<<6,R,L&63});return;}
	i.ope.push_back(Triple{x<<6,L|63,L&63});
	i.ope.push_back(Triple{y<<6,R,0});
	L=x,R=y-2;
	if(L<=R) i.ope.push_back(Triple{C,C+R,L&63});
}
void Bru(msg &i,int K)
{
	int L=i.L,R=i.R,x=L/S,y=R/S,a;
	if(x==y) {for(int j=L;j<=R;j++) a=A[j]%K,i.minn=(a<i.minn ? a : i.minn); return;}
	for(int j=(x+1)*S-1;j>=L;j--) a=A[j]%K,i.minn=(a<i.minn ? a : i.minn);
	for(int j=y*S;j<=R;j++) a=A[j]%K,i.minn=(a<i.minn ? a : i.minn);
}
void Query(msg &i,int K)
{
	int x;
	for(Triple j : i.ope)
		x=B[j.a+ctz(stk[j.b]>>j.c<<j.c)]-K,i.minn=(x<i.minn ? x : i.minn);
}

int main()
{
	for(int i=1;i<=MAXV;i++)
		for(int j=0;j<=MAXV;j+=i)
			fac[j].push_back(i);
	n=Read()-1,m=Read();
	for(int i=0;i<=n;i++) buc[A[i]=Read()].push_back(i);
	tmp.minn=INF;
	for(int i=1;i<=m;i++) tmp.L=Read()-1,tmp.R=Read()-1,tmp.ID=i,Q[Read()].push_back(tmp);
	Build();
	for(int i=1;i<=MAXV;i++)
	{
		int cnt=0;
		for(msg &j : Q[i]) GetIndex(j),cnt+=j.ope.size();
		if(n<=2.0*cnt*(MAXV/i))
		{
			for(int j=0;j<=n;j++) sgt[n+1+j]=A[j]%i;
			for(int j=n;j;j--) sgt[j]=min(sgt[j<<1],sgt[j<<1|1]);
			for(msg &j : Q[i]) ans[j.ID]=GetMin(j.L,j.R);
			Q[i].clear();
		}
		else for(msg &j : Q[i]) Bru(j,i);
	}
	for(int i=MAXV;i>=0;i--)
	{
		for(int j : buc[i]) Modify(j,i);
		for(int j : fac[i]) for(msg &k : Q[j]) Query(k,i);
	}
	for(int i=1;i<=MAXV;i++) for(msg j : Q[i]) ans[j.ID]=j.minn;
	for(int i=1;i<=m;i++) Print(ans[i]),putchar('\n');
	return 0;
}
```
