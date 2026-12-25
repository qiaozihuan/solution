$\mathcal O(n^2\log n)$ 做法非常简单了。

---

考虑先经过几步简单的转化，转化为一个序列上两个不交的不降子序列的并最大，其他题解已经很清楚了此处不再赘述。

考虑 dp 之，$f_{i,j}$ 表示现在一个 LIS 的末尾位于 $i$，另一个 LIS 的末尾位于 $j$，不妨钦定 $i>j$。于是我们容易写出转移：

$$
f_{i,j}\gets 
\begin{cases}
f_{k,j}+1,&i>k\land a_i\ge a_k\\
f_{j,k}+1,&i>j\land a_i\ge a_k
\end{cases}
$$

考虑按照第一维从左往右转移，这样是 $\mathcal O(n^3)$ 的，可以获得 $60$ 分。

两条转移都显然可以优化：对每个 $j$ 开一棵 BIT 维护单点取 $\max$ 和前缀 $\max$ 即可。时间复杂度 $\mathcal O(n^2\log n)$。

代码用推的方式，想清楚就很好写：

```cpp
int n;
int dp[2010][2010];
pii pos[2010];
int tot;
map <int,int> p;
struct BIT{
	int k[2010];
	void add(int p,int x){
		while(p<=n+1){
			k[p]=max(k[p],x);
			p+=lowbit(p);
		}
	}
	int query(int p){
		int ans=0;
		while(p){
			ans=max(ans,k[p]);
			p-=lowbit(p);
		}
		return ans;
	}
} T[2010],G[2010];
int main(){
#ifdef Shun
	freopen(".in","r",stdin);
	freopen(".out","w",stdout);
#endif
	ios::sync_with_stdio(false);
	cin>>n;
	fr1(i,1,n) cin>>pos[i].fi>>pos[i].se;
	sort(pos+1,pos+n+1);
	p[0]=1;
	fr1(i,1,n) p[pos[i].se]=1;
	for(auto &i:p) tot++,i.se=tot;
	fr1(i,0,n) pos[i].se=p[pos[i].se];
	fr1(i,1,n){
		fr1(j,0,i-1){
			dp[i][j]=max({1,G[j].query(pos[i].se),T[j].query(pos[i].se)});
		}
		fr1(j,0,i-1){
			T[i].add(pos[j].se,dp[i][j]+1);
			G[j].add(pos[i].se,dp[i][j]+1);
		}
	}
	int maxn=0;
	fr1(i,1,n) fr1(j,0,i-1) maxn=max(maxn,dp[i][j]);
	cout<<maxn<<'\n';
	ET;
}
//ALL FOR Zhang Junhao.
```
