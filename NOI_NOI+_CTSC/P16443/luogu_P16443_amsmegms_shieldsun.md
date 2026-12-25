题意很简单，不再赘述。

先看无解的情况：
1. 当 e$b_{i,j}\ne b_{j,i}$ 时无解。

2. 当 $b_{i,i}$ 为奇数时无解。

证明一下：

首先，因为有 $a_{i,j}+a_{j,i}=b_{i,j}$，可以得出 $b_{i,j}=b_{j,i}$。第一个条件有了。

其次，在矩阵的对角线上时 $b_{i,i}=2\times a_{i,i}$。第二个条件也有了。

然后开始填矩阵。很明显，当 $b_{i,j}$ 为偶时，还是因为 $a_{i,j}+a_{j,i}=b_{i,j}$，所以 $a_{i,j}=a_{j,i}=\frac{b_{i,j}}{2} $。

再来考虑 $b_{i,j}$ 为积时的情况。为了方便，先设$a_{i,j}=a_{j,i}=\left \lfloor \frac{b_{i,j}}{2} \right \rfloor $。此时再给 $a_{i,j}$ 或 $a_{j,i}$ 中的任意一个加一就能满足 $a_{i,j}+a_{j,i}=b_{i,j}$。但是我们还要满足 $\left \lfloor \frac{1}{2} \sum\limits_{i=1}^{n} b_{i,j} \right \rfloor \le  \sum\limits_{i=1}^{n} a_{i,j} \le \left \lceil \frac{1}{2} \sum\limits_{i=1}^{n} b_{i,j} \right \rceil$ 和 $\left \lfloor \frac{1}{2} \sum\limits_{j=1}^{n} b_{i,j} \right \rfloor \le  \sum\limits_{j=1}^{n} a_{i,j} \le \left \lceil \frac{1}{2} \sum\limits_{j=1}^{n} b_{i,j} \right \rceil$。

于是我们在 $b_{i,j}$ 为积时，将 $i$ 和 $j$ 连边。这时 $a_{i,j}$ 或 $a_{j,i}$ 加一就相当于是给这条边定向。

同时很容易发现，只要行满足，列就可以满足。所以我们只用考虑行。

此时再来看上面的约束。先把 $a$ 第 $i$ 行的和转化一下。$a$ 第 $i$ 行的和就可以转化为 $b$ 第 $i$ 行的和的一半下取整再加上 $i$ 点的出度。$b$ 第 $i$ 行的和的一半下取整相当于 $b$ 第 $i$ 行的和减去 $i$ 点的连边数量再除以二。

形式化的，设 $i$ 点的连边数量为 $cnt_i$，$i$ 点的出度为 $to_i$，$a$ 第 $i$ 行的和为 $r_i$，$b$ 第 $i$ 行的和为 $s_i$。

那么，$r_i=\frac{s_i-cnt_i}{2}+to_i$。

同时又因为：$\left \lfloor\frac{s_i}2 \right \rfloor \le r_i\le\left \lceil \frac{s_i}2\right \rceil$。

将等式带入不等式化简可得：$\left |cnt_i- 2\times to_i \right |\le1$。

说白来就是每个点的入度和出度差不超过一。

现在我们的问题就是如何给图定向，使得每个点的入度和出度差不超过一。

容易发现这也就是欧拉路径的性质。

同时，由于度数和为偶数。所以积度点一定只有偶数个。只要把它们都向一个虚点 0 连边。然后就可以保证每个点的度数都为偶数。此时我们就可以求出欧拉回路，根据欧拉回路定向即可。

::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2205;
int t,n,b[N][N],a[N][N],in[N],st[N];
vector<int> e[N];
int f[N][N];
bool vis[N];
void Hierholzer(int u){
	vis[u]=1;
	for(int i=0;i<e[u].size();i=max(i+1,st[u])){
		if(f[e[u][i]][u]||f[u][e[u][i]]) continue;
		f[e[u][i]][u]=1;
		st[u]=i+1;
		a[u][e[u][i]]++;
		Hierholzer(e[u][i]);
	}
}
void init(){
	for(int i=0;i<=n;++i){
		for(int j=0;j<=n;++j){
			b[i][j]=0;
			a[i][j]=0;
			f[i][j]=0;
		}
	}
	for(int i=0;i<=n;++i){
		e[i].clear();
		in[i]=0;
		vis[i]=0;
		st[i]=0;
	}
}
int main(){
	cin>>t;
	while(t--){
		scanf("%d",&n);
		for(int i=1;i<=n;++i){
			for(int j=1;j<=n;++j){
				scanf("%d",&b[i][j]);
				a[i][j]=b[i][j]/2;
			}
		}
		bool fl=0;
		for(int i=1;i<=n;++i){
			for(int j=1;j<=n;++j){
				if(b[i][j]!=b[j][i]||b[i][i]%2==1){
					fl=1;
					break;
				}
			}
			if(fl) break;
		}
		if(fl){
			printf("No\n");
			init();
			continue;
		}
		for(int i=1;i<=n;++i){
			for(int j=i+1;j<=n;++j){
				if(b[i][j]%2!=0){
					e[i].push_back(j);
					e[j].push_back(i);
					in[i]++;
					in[j]++;
				}
			}
		}
		for(int i=1;i<=n;++i) if(in[i]%2) e[i].push_back(0),e[0].push_back(i);
		for(int i=0;i<=n;++i){
			if(!vis[i])Hierholzer(i);
		}
		printf("Yes\n");
		for(int i=1;i<=n;++i){
			for(int j=1;j<=n;++j){
				printf("%d ",a[i][j]);
			}
			printf("\n");
		}
		init();
	}
	return 0;
}
```

::::
