我什么时候才能想到利用“错解不优”优化啊。

场上认为这是神秘 dsu 题而没做出来，hbw 是 fvv。

看到随便选数异或，想到线性基，也就是说在做完所有代价为 $0$ 的操作之后剩下的连通块最多有 $\log$ 个。

构建线性基。对于线性基以外的点，如果它是由线性基集合的子集 $S$ 异或来的，那么所有 $S$ 的并集都能用 $0$ 代价连通。这里可以利用[ CF251D 题解里的做法](https://www.luogu.com.cn/article/hx4enspm)来处理。

这个结论的证明：对于两个元素，如果它们分别是由 $S_1$ 和 $S_2$ 异或来的，那么同时选它们两个就可以让它们和另一个集合里的元素也连通。最后可以让所有 $S$ 的并集连通。

现在应该剩下一个大连通块和若干个散点。考虑状压 DP。记 $f_{S}$ 表示将 $S$ 集合连通的最小代价，$g_S$ 表示选择 $S$ 集合的代价（如果 $S$ 包含那个大连通块，把其他的异或起来去线性基里查最小即可；如果不包含，那就是所有元素的异或），那么有：（对于集合 $S$ 和 $T$，$S-T$ 表示在 $S$ 中却不在 $T$ 中的元素集合。）

$$ f_S=\min_{T \sube S} (f_T+\min_{(T-S)\sube Q, T \cap Q \ne \varnothing}g_Q)$$

我们发现这个 $T$ 和 $Q$ 有交的限制很不好处理。但我们注意到，$a \\ \mathrm{xor}\\ b \le a + b$，也就是说 $T$ 和 $Q$ 不交一定是不优的。（异或是不进位加法，肯定比正常的加法要小。）

那么，有交的限制没了，可以直接先处理出 $h_S=\min_{S \sube T}g_T$，然后就能 $O(1)$ 转移了。代码里直接在 $g$ 数组上操作了。

考虑边界。显然 $f_{\varnothing}=0$。你可能会认为只有一个元素的集合的 $f$ 也为 $0$，但这其实不对。如果回到之前那个保证有交的式子，那这样是对的；但如果不保证有交，你这相当于直接扣掉这个连通块的代价，那个异或的不等式因为少了一项就不成立了。

这就引出了一个特殊情况：连通块只有 $1$ 个时要输出 $0$。

又有另一个特殊情况：如果只有一个点权非 $0$ 的点（不是连通块），并且有 $0$，你需要用一次额外的操作把所有 $0$ 和这个点连起来，答案就是那个点的点权。如果有多个点权非 $0$ 的点，你只需要简单忽略 $0$ 就可以，因为每一次操作选中所有 $0$ 不改变代价。

转移需要枚举子集，复杂度 $O(n^{\log_2 3})$。（其实是以 $3$ 为底，线性基的大小为指数的一个指数函数，但我不希望指数里有带 $\log$ 的变量。）

:::info[Code Time]

```
#include <bits/stdc++.h>
using namespace std;
const int N=100007,B=17,V=(1<<B)+7;
struct base{
	int a[B],l[B],p[B],cnt; // a,l,p 分别表示线性基在这个位置的值、它是由哪些数异或出的、它的原始下标。
	int insert(int x,int y){
		int qwq=0;
		for(int i=B-1;~i;i--) if((x>>i)&1){
			if(a[i]) x^=a[i],qwq^=l[i];
			else return a[i]=x,l[i]=qwq|(1<<cnt),p[cnt++]=y,0;
		}
		return qwq;
	}
	int query(int x){ //查询 x 和线性基里的数能异或出的最小值。这个函数被调用的时候线性基里的所有数都一定能被线性基外的数异或出来，所以不用排除异或 0 的情况。
		for(int i=B-1;~i;i--) if((x^a[i])<x) x^=a[i];
		return x;
	}
} bs,hbw; // hbw 这种变量名肯定得是非 int 变量。
int f[V],g[V],a[N],b[B],cnt,flc,qwq,awa;
int main(){
	cin.tie(0)->sync_with_stdio(0);
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		if(a[i]){qwq++;awa=a[i];flc|=bs.insert(a[i],i);}
	}
	if(n==1){cout<<"0\n";return 0;}
	if(qwq==1){cout<<awa<<'\n';return 0;} // 特判单个非 0。
	if(flc){
		for(int i=flc;i;i-=(i&-i)) hbw.insert(a[bs.p[__lg(i&-i)]],0); //把能被原线性基（bs）外的数异或出的数插入 hbw 线性基。
		for(int i=0;i<B;i++) if(bs.p[i]&&!((flc>>i)&1)) b[cnt++]=a[bs.p[i]]; //处理连通块。不过把这一行的 if 里的 p 换成 a 就会 WA on 18，我不知道为什么。
	}else{
		for(int i=1;i<=n;i++) if(a[i]) b[cnt++]=a[i]; //如果没有线性基外的元素或者线性基外都是 0，那么直接对所有非 0 点进行状压。此时没有代价为 0 的操作可做。
	}
	for(int i=1;i<(1<<cnt);i++) g[i]=g[i^(i&-i)]^b[__lg(i&-i)];
	if(flc){
		cnt++; // 大连通块。
        for(int i=1<<(cnt-1);i<(1<<cnt);i++) g[i]=hbw.query(g[i^(1<<(cnt-1))]);
	}
	if(cnt<=1){cout<<"0\n";return 0;} // 全 0 或者只有一个大连通块的特殊情况。
	for(int i=(1<<cnt)-1;~i;i--) for(int j=i;j;j-=(j&-j)) g[i-(j&-j)]=min(g[i-(j&-j)],g[i]);
	memset(f,'?',sizeof(f)); //初始化 inf。
	f[0]=0;
	for(int i=1;i<(1<<cnt);i++){
		int j=(i-1)&i;
		do{
			f[i]=min(f[i],f[j]+g[i^j]);
			j=(j-1)&i;
		}while(j!=i);
	}
	cout<<f[(1<<cnt)-1]<<'\n';
}
```
:::
