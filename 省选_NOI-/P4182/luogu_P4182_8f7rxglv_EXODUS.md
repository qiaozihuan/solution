# Part 1：前言

比较典的一个题。

# Part 2：正文

观察数据范围大概能猜测到这个题的复杂度大概是 $O(nk)$，因此考虑一些 dp，设 $f(i,j)$ 表示考虑到前 $i$ 个区间，删除了 $j$ 个区间且强制钦定第 $i$ 个区间不被删的答案。现在的问题主要在于如何转移。

观察题目的性质，不难发现若存在区间 $A:[l_A,r_A],B[l_B,r_B]$ 满足 $l_A\leq l_B\leq r_B\leq r_A$，删去 $B$ 区间不会使答案变劣。因此我们不妨首先删去所有的满足 $B$ 的性质的区间。注意到做完这一过程以后，若我们把所有区间按照左端点升序排序，则右端点不降。按顺序考虑每一个区间，那么此时对于一个区间，若其被选，根据上述的性质，其贡献一定只和上一个被选择的区间相关。因此我们有了一个 $O(nk^2)$ 的做法。即枚举 $p\in [i-k-1,i)$，转移为，$f(i,j)\leftarrow f(p,j-(i-p-1))+r_i-\max(l_i,r_p)$。

然后考虑优化。把最值拆掉，分情况讨论。若区间不交，那么相当于对满足条件的 $p$ 的 $f(p,j-(i-p-1))$ 取最值，若相交，则是一个单调队列的形式，将 $f(p,j+p+1-i)-r_p$ 用单调队列维护即可。一种写法是直接开 $n$ 条，另一种写法是将转移分层，外层枚举 $j-i$ 的值即可用一条单调队列维护。


# Part 3：代码

```cpp
const int N=1e5+7,K=1e2+7;
int n,k;
int f[N][K];
pair<int,int>seg[N];

void solve(){
	read(n,k);
	for(int i=1;i<=n;i++)read(seg[i].first,seg[i].second);
	sort(seg+1,seg+n+1);
	int R=0,pos=0;
	for(int i=1;i<=n;i++)
		if(seg[i].second>R)
			seg[++pos]=seg[i],R=seg[i].second;
	k-=n-pos;
	n=pos;
	// for(int i=1;i<=n;i++)
	// 	printf("%d %d\n",seg[i].first,seg[i].second);
	if(k<=0){
		R=seg[1].first;int ans=0;
		for(int i=1;i<=n;i++)
			ans+=seg[i].second-max(seg[i].first,R),R=seg[i].second;
		printf("%d\n",ans);
	}
	memset(f,0xcf,sizeof(f));
	for(int i=0;i<=k;i++)f[i][i]=0;
	for(int j=1;j<=n;j++){
		deque<int>q;
		int mxv=0xcfcfcfcf;
		for(int cur=0,i=j;cur<=min(k,n-j);cur++,i++){
			while(!q.empty()&&seg[q.front()].second<=seg[i].first)
				mxv=max(mxv,f[q.front()][q.front()-j+1]),q.pop_front();
			if(seg[i-1].second<=seg[i].first)
				mxv=max(mxv,f[i-1][i-j]);
			else{
				while(!q.empty()&&f[q.back()][q.back()-j+1]-seg[q.back()].second<=f[i-1][i-j]-seg[i-1].second)
					q.pop_back();
				q.push_back(i-1);
			}
			f[i][cur]=mxv-seg[i].first+seg[i].second;
			if(!q.empty())
				f[i][cur]=max(f[i][cur],f[q.front()][q.front()-j+1]-seg[q.front()].second+seg[i].second);
		}
	}
	int ans=0;
	for(int i=n-k;i<=n;i++)
		ans=max(ans,f[i][k-n+i]);
	printf("%d\n",ans);
	return;
}
```
