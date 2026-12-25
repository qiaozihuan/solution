提供一种新的从 $O(3^nn^2)$ 优化到 $O(3^n)$ 的方法，思路来源于机房大佬。

朴素的dp还是一样的：

$$ans=\sum \limits_{S=1}^{2^n-1} f(S)g(S) $$

其中 $f(S)$ 表示状态 $S$ 的中的点集构成连通块的概率，$g(S)$ 表示 $S$ 中的点集构成的连通块与外部割裂的概率。

但是发现 $f(S)$ 不好直接算，我们钦定 $S$ 中编号最小的点为关键点，可以直接 $lowbit$ 计算，令 $x$ 为 $S$ 中关键点，考虑容斥:

$$f(S)=\sum \limits_{T\subset S \& x\subset T} f(T)\times E(S\setminus T,T)$$

其中 $E(X,Y)$ 表示 $X$ 中的点与 $Y$ 中的点割裂的概率,$O(n^2)$ 求这个 $E$ 是很容易的，此时dp的复杂度为 $O(3^nn^2)$，考虑预处理出 $P_{i,S}$ 表示点 $i$ 与集合 $S$ 中的点全部割裂的概率，时间复杂度 $O(2^nn)$。

下来就是神奇的部分了，考虑改变枚举方式：

$$f(S\cup T)=\sum \limits_{x\subset S\& S \cap T=\emptyset} f(S)\times E(S,T)$$

我们枚举 $S$，因为关键点在 $S$ 中，那么 $T$ 不能枚举编号比 $x$ 小的点，如果从小到大枚举 $T$，那么转移可以计算 $E$ 可以做到 $O(1)$ 的转移：

$$ E(S,T)=E(S,T')\times P_{y,S} $$

$$ T'=T-\operatorname{lowbit}(T) $$

其中 $y$ 表示 $T$ 中编号最小的点，此时计算 $E$ 的复杂度从 $O(n^2)$ 减少到了 $O(1)$，总复杂度为 $O(3^N)$。

最后附上代码~~有点丑陋~~：

```cpp
#include<bits/stdc++.h>

const int maxn=20;
const int maxm=(1<<18)+5;

int n,lg[maxm];
double a[maxn][maxn],f[maxm],g[maxm],ans;
double t1[maxn][maxm],p[maxm];

int lowbit(int x){return x&-x;}

double calc(int s){
	double res=1;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(i==j)continue;
			if((s&(1<<(i-1)))&&((s&(1<<(j-1)))==0)){
				res=res*(1.0-a[i][j]);
			}
		}
	}
	return res;
}

void work(){
	p[0]=1;
	for(int s=1;s<(1<<n);s++)f[s]=1;
	for(int s=1;s<(1<<n);s++){
		int x=lowbit(s);
		int t=(((1<<n)-1)^s),y=lg[x];
//		memset(p,0,sizeof(p));p[0]=1;
		t=(t>>(y+1));t=(t<<(y+1));
		for(int i=t&(t-1);i;i=(i-1)&t){
			int T=(t^i);
			p[T]=p[T-lowbit(T)]*t1[lg[lowbit(T)]+1][s];
			f[T|s]-=f[s]*p[T];
		}
		if(t!=0){
			p[t]=p[t-lowbit(t)]*t1[lg[lowbit(t)]+1][s];
			f[t|s]-=f[s]*p[t];	
		}
	}
}

void init(){
	for(int i=1;i<=n;i++){
		for(int s=1;s<(1<<n);s++){
			if(s&(1<<(i-1)))continue;
			double res=1;
			for(int k=1;k<=n;k++){
				if(s&(1<<(k-1)))res=res*(1-a[i][k]);
			}
			t1[i][s]=res;
		}
	}
}

int main(){
	scanf("%d",&n);
	for(int i=2;i<maxm;i++)lg[i]=lg[i>>1]+1;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			scanf("%lf",&a[i][j]);
		}
	}
	init();
	for(int s=1;s<(1<<n);s++)g[s]=calc(s);
	work();
	for(int s=1;s<(1<<n);s++)ans+=g[s]*f[s];
	printf("%lf",ans);
	return 0;
}

```

模拟赛出了这道题，场上只会指数级枚举边的暴力...
