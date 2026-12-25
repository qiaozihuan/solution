挺有趣的构造题，作者思考过程：$n=1$ 或 $2$ $\rightarrow$ 奇数做法 $\rightarrow$ 无解情况 $\rightarrow$ 暴搜 $n=6$ $\rightarrow$ 找规律$\rightarrow$ 偶数做法。

记号:

- $\oplus$：按位异或。

## $n=1$ 或 $2$

- $n=1$：不需要边。
- $n=2$：样例中给出了，无解。

## $n>2$ 且是奇数

注意到如果 $i$ 是偶数，那么 $i\oplus i+1=1$，所以我们倾向于这样两个两个去连，且这两个互相最好不要连边。

既然题目要求连通，那么连的越多越好。

对于 $1$，向 $2\sim n$ 全都连，异或和是 $0$ 或者 $1$。

对于非 $1$ 奇数 $i$，向其他所有点连，除了 $i-1$，则异或和也会是 $0$ 或者 $1$。

对于偶数 $i$，向其他所有点连，除了 $i+1$，则异或和也会是 $0$ 或者 $1$。

不难验证，上述三个 $0$ 或者 $1$ 是相等的。在 $n\bmod 4=1$ 的时候都是 $0$，在 $n\bmod 4=3$ 的时候都是 $1$，所以直接就做完了。

拼无解可以获得 $56$ 高分。

## 无解情况

当 $n=2^k$（$k$ 是整数）且 $k>0$ 的时候，发现点 $n$ 相邻点异或和一定 $<2^k$，而因为图连通，所以至少一个点连了 $n$，又因为没有其他点可以异或抵消掉 $2^k$ 这一位，所以其相邻点异或和一定 $\ge 2^k$，此产生不同，故无解。

大胆猜测只有这种情况无解，~~交一发可以发现是正确的~~。

## n 是偶数且不是 $2$ 的幂次

### 打表 $n=6$（可略过此部分，仅作思路来源参考）

发现只有一组解：

```
12
1 2
1 3
1 4
1 5
2 3
2 4
2 6
3 5
3 6
4 5
4 6
5 6
```

这有啥规律？用~~注意力注意一下~~。

- $1$ 连向 $2\sim n-1$；
- 把 $6$ 二进制拆位，是 $2^1,2^2$，即 $2,4$，再把最低位 $2^1$ 增加 $1$，变成 $3,4$。
- 除了 $3,4$ 的 $2\sim n-1$ 的点都向 $3,4$ 和 $6$ 连边。
- $3,4$ 也向 $6$ 连边。

按照上述方法，可以得到答案图。

---

重新写一下：

- 把 $n$ 二进制拆位，即得到自然数集合 $I$ 使得 $\sum_{i\in I}2^i=n$，定义集合 $S=\{\, 2^x \mid x\in I \,\}$。取出 $S$ 中最小元素，将其增加 $1$ 后放回集合。
- $\forall 2\le u<n$ 且 $u\notin S$，将 $u$ 向 $\forall v\in S$ 连边。
- $\forall 2\le u<n$，$1$ 向 $u$ 连边。
- $\forall 2\le u<n$，$u$ 向 $n$ 连边。

当 $n\bmod 4=2$ 的时候，$2\oplus 3\oplus \dots\oplus n-1=0$，这是 $1$ 和 $n$ 的邻居异或和。

而对于 $\forall 2\le u<n$，经过分析发现邻居异或和也是 $0$。

所以 $n\bmod 4=2$ 可以用这个构造解决，拼前面的获得 $80$ 高分。

接下来看看能不能稍微改改就做出 $n\bmod 4=0$，算一算发现这种情况之中，其他点邻居异或和是 $0$，只有 $1,n$ 和 $S$ 中的点邻居异或和是 $1$。这好办呀！

在原来方案中，$1$ 连向 $2\sim n-1$。

现在我们改成，$1$ 连向 $2\sim n$ 中不属于 $S$ 的点。

容易发现此时所有数异或和都是 $0$ 啦。

## Code（附 SPJ）

```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
int T,n;
bool e[105][105],vis[105];
vector<pii> ans;
vector<int> b;
void gb(){ // 得到 S 并存在 b 中
	b.clear(),memset(vis,0,sizeof(vis));
	int tmp=0,val=n;
	for(int i=1;i<=n-1;i++) tmp^=i;
	b.push_back((val&-val)+1);
	val-=val&-val;
	while(val) b.push_back(val&-val),val-=val&-val;
	for(int u:b) vis[u]=1;
}
signed main(){
	cin>>T;
	while(T--){
		cin>>n; memset(e,0,sizeof(e)),ans.clear();
		if(n==1){cout<<"0\n";continue;}
		else if((1<<__lg(n))==n){cout<<"-1\n";continue;}
		else if(n%2==1){
			for(int i=2;i<=n;i++) ans.push_back({1,i}),e[1][i]=e[i][1]=1;
			for(int i=2;i<=n;i++){
				for(int j=1;j<=n;j++){
					if((i%2==0&&j==i+1)||(i%2==1&&j==i-1)||i==j) continue;
					if(!e[i][j]) ans.push_back({i,j}),e[i][j]=e[j][i]=1;
				}
			}
		}else{
			gb();
			if(n%4==0){
				for(int i=2;i<=n;i++) if(!vis[i]) ans.push_back({1,i});
			}else{
				for(int i=2;i<=n-1;i++) ans.push_back({1,i});
			}
			for(int i=2;i<=n-1;i++){
				if(!vis[i]) for(int v:b) ans.push_back({i,v});
				ans.push_back({i,n});
			}
		}
		cout<<ans.size()<<endl;
		for(auto &[u,v]:ans) cout<<u<<" "<<v<<endl;
	}
	return 0;
}
//SPJ
//vector<int> g[105];
//for(int i=1;i<=n;i++) g[i].clear();
//for(auto &[u,v]:ans) g[u].push_back(v),g[v].push_back(u);
//int tar=0;
//for(int v:g[1]) tar^=v;
//cout<<"tar="<<tar<<endl;
//for(int i=2;i<=n;i++){
//	int cur=0;
//	for(int v:g[i]) cur^=v;
//	if(cur!=tar) cout<<"wrong on "<<i<<" "<<cur<<endl;
//}
```
