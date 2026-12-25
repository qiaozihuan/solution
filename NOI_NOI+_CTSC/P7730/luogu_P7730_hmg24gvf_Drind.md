## 题目解析

题目给定 $m$ 个操作，每个操作可以选定长度为 $l_i$ 的区间消耗 $c_i$ 费用把区间加或减去 1（单个操作只能进行加或减）。求使得整个序列变得不减所花费最小费用。

首先我们考虑差分，现在我们的目标变成让差分数组变成全部变成非负的。

我们在看操作，变成了从差分数组上一个点上取 1 的值给到差分数组另一个点上。那么我们就想到了费用流模型。

我们设流量为差分数组的值，那么我们从源点向序列里每个正的点连一条流量为他的权值的边，意味着它拥有这么多流量可以分给别人，同理每个负的点向汇点连流量为他的相反数的边，意味着它需要这么多流量保证序列不减。

对于每个长度为 $l_i$ 的区间，我们暴力给他的 $n-l_i$ 种可能全部连上边，流量为无限大，费用为 $c_i$。

对于差分数组的第一个数，因为序列里的数不能小于 0，所以处理方法和其他一样。

对于差分数组里的最后一个数，他想取啥值都可以，所以从源点向他连一条流量为无穷大的边。

去掉费用流板子后代码如下：

```cpp
int E[2][N];
int a[N],del[N];

inline void fake_main(){
	memset(head,-1,sizeof head); mncos=0;
	int n,m; cin>>n>>m; int tot=0;
	for(int i=1;i<=n;i++) cin>>a[i]; a[n+1]=0;
	for(int i=1;i<=n;i++) del[i]=a[i]-a[i-1];
	
	s=n+2,t=s+1;
	adde(s,n+1,inf,0);
	for(int i=1;i<=n;i++){
		if(del[i]>0) adde(s,i,del[i],0);
		else{
			adde(i,t,-del[i],0); tot-=del[i]; 
		}
	}
	
	memset(E,0x3f,sizeof E);
	for(int i=1;i<=m;i++){
		char ch; int l,c; cin>>ch>>l>>c;
		if(ch=='+') ch=1; else ch=0;
		E[ch][l]=min(E[ch][l],c);
	}
	
	for(int i=1;i<=n;i++){
		for(int j=1;j+i<=n+1;j++){
			if(E[0][i]!=inf) adde(j,j+i,inf,E[0][i]);
			if(E[1][i]!=inf) adde(j+i,j,inf,E[1][i]);
		}
	}
	
	int tmp=mcmf();
	if(tmp>=tot) cout<<mncos<<"\n";
	else cout<<"-1\n";
}
```
