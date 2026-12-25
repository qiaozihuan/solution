## 前置知识

* 数据结构

（真就一场三道大数据结构呗）

## Part1

首先会发现这个 $a+b$ 很有趣，为什么一定要 $a+b$，而不是直接让 $b=a+b$，这提示我们这道题和这个性质有关。

考虑这个东西像什么，不难想到让 $[a,a+b]$ 当作一个区间，那么可以选到就是区间有交。

现在问题等价于对于 $i$ 前面与它相交的区间的 $\operatorname{mex}$。

但是这个东西感觉直接做是没有前途的。

## Part2

那么位置，次序的角度都不好做，我们是否能直接考虑答案呢？

发现可行。先考虑 $\operatorname{mex} = 0$ 的区间，等价于从前往后依次选取和前面都不相交的区间。

即每次选择一个区间，删除这个区间，把剩下的分成两段，每段查询包含里面的下标最小的区间，把这两个区间加入队列中，继续做。

限制是两维的，各种数据结构可以上了。

## Part3

做完 $\operatorname{mex} = 0$ 的区间之后，我们发现 $\operatorname{mex} = 1$ 的区间一定会和一个 $\operatorname{mex} = 0$ 的区间相交，所以这些区间的选择方法和 $= 0$ 的情况相同。

对于 $\operatorname{mex} = 1,2,…$ 的区间，依次处理即可。

复杂度依数据结构，我的实现是 $O(n\log ^2 n)$ 的。

## Code

数据结构题传统，仅给出主函数。

```cpp
const int N=5e5+5;
const int inf=INT_MAX;
int n,a[N],b[N],f[N],pre[N],S;
set<int>now;
priority_queue<int,vector<int>,greater<int>>res;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	tr_sum[0]=inf;
	cin>>n;
	for(int i=1;i<=n;++i)cin>>a[i];
	for(int i=1;i<=n;++i){
		cin>>b[i];
		b[i]+=a[i];
		pre[++tot]=a[i];
	}
	pre[++tot]=inf;
	sort(pre+1,pre+tot+1);
	tot=unique(pre+1,pre+tot+1)-pre-1;
	for(int i=1;i<=n;++i)a[i]=lower_bound(pre+1,pre+tot+1,a[i])-pre;
	for(int i=1;i<=n;++i)add(a[i],i,1,tot,1);
	for(int i=0;i<=n;++i){
		if(S==n)break;
		solve(1,tot);
		now.clear();
		now.insert(0);
		now.insert(tot+1);
		while(res.size()){
			int pos=res.top();
			res.pop();S++;
			f[pos]=i;
			int l=a[pos],r=upper_bound(pre+1,pre+tot+1,b[pos])-pre-1;
			solve(*--now.lower_bound(l)+1,l-1);
			solve(r+1,*now.upper_bound(r)-1);
			now.insert(l);now.insert(r);
		}
	}
	for(int i=1;i<=n;++i)cout<<f[i]<<' ';
	cout<<'\n';
	return 0;
}
```
