好写的题目。

题意：区间 $01$ 背包。

好的，我们有一个显然的线段树上的暴力。

维护一个在线段树上维护背包，每个节点记录 $[l,r]$ 中体积为 $i$ 时最大价值，那么恭喜你，你得到了一个时间 $O(nt^2+m\log nt^2)$，空间 $O(nt)$ 的做法，复杂度究极螺旋起飞爆炸。

我们是靠为啥炸的那么逆天，不就是合并两个背包（$O(t^2)$）嘛。

意思就是说我们要规避这种~~究极螺旋起飞爆炸~~的合并。

可是你不合并，暴力做啊？！我们又发现一个这样的事实：我们要是询问的区间 $[l,r]$ 合并过程只用两个区间，那么我们设这两个区间维护的上述的信息为 $A_i,B_i$，那么我们只需要知道合并后的一个信息这次询问的体积 $t$ 的最大价值是不是等于 $\max_{i=0}^tA_iB_{t-i}$，$O(t)$ 解决。

那么我们每次就要保证他只由两个区间合并，然后我们就有一个科技可以维护（也不是很科技）：猫树。

我们来看我们的线段树架构：

![](https://cdn.luogu.com.cn/upload/image_hosting/ysncna1l.png)

绿色是端点，红色是 $mid$，线段树告诉我们，一个区间至多分为图上的 $O(\log n)$ 个区间。这个性质多么美好啊，但是 $O(t^2)$ 的合并复杂度把我们打回了现实。

而猫树干了些什么呢？我们考虑这个东西：对于每个节点我们考虑不记录一个节点的信息，而是记录以 $mid$ 开始的前后缀，那么我们查询的时候，这样做：

若左右端点在 $mid$ 两边合并 $O(t)$，否则递归到左右子树上。

还没完，存在一个方法可以 $O(1)$ 查出这个查询会在哪里被计算，也就是说去掉了递归的过程，我们可以 $O(t)$ 解决一个询问。由于之后还有点小优化，使得本题做法与这完全无关，所以不讲 ~~（其实就是不会）~~，可以查询 oi-wiki 自己了解。

我们发现我们把上面那个树要是存下来你就有 $O(nt\log n)$ 的空间啦，直接去世。

别急，又没有强制在线慌啥。

考虑离线，考虑解决所有在 $[l,r]$ 区间的问题，定个 $mid$，然后处理出前后缀，然后在左右两边的递归，否则前后缀合并出答案，空间复用一下就过啦。

这种离线后采用类似猫树的分治树解决静态查询问题的方法称为猫树分治。

我的代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	int id,l,r;
	int t;
}Q[200005],b[200005];
int ans[200005],L[40005][205],R[40005][205];
int n,m,h[40005],w[40006];
void solve(int l,int r,int ql,int qr){
	if(l>r)return ;
	
//	for(int i=ql;i<=qr;i++)cout<<Q[i].id<<" ";
//	cout<<"\n";
	int mid=(l+r)>>1,nqr=qr+1,nql=ql-1;
//	cout<<l<<" "<<r<<" "<<mid<<" "<<ql<<" "<<qr<<"\n";
	for(int i=l;i<=r;i++)for(int j=0;j<=200;j++)L[i][j]=R[i][j]=0; 
	for(int i=mid;i>=l;i--){
		for(int j=0;j<=200;j++){
			if(j>=h[i])L[i][j]=max(L[i+1][j-h[i]]+w[i],L[i+1][j]);
			else L[i][j]=L[i+1][j]; 
		}
	} 
	for(int i=mid+1;i<=r;i++)for(int j=0;j<=200;j++){
		if(j>=h[i])R[i][j]=max(R[i-1][j-h[i]]+w[i],R[i-1][j]);
		else R[i][j]=R[i-1][j];
	}
	if(l==r){
		for(int i=ql;i<=qr;i++){
			ans[Q[i].id]=L[Q[i].l][Q[i].t];
		}
		return ;
	}
	for(int i=ql;i<=qr;i++)b[i]=Q[i];
	for(int i=ql;i<=qr;i++){
//		cout<<b[i].id<<" "<<b[i].l<<" "<<b[i].r<<"\n";
		if(b[i].r<=mid){
			Q[++nql]=b[i];
			continue;
		}
		if(b[i].l>=mid+1){
			Q[--nqr]=b[i];
			continue;
		}
//		cout<<b[i].id<<" ";
		int sum=0;
		for(int j=0;j<=b[i].t;j++){
//			cout<<L[Q[i].l][j]+R[Q[i].r][Q[i].t-j]<<"\n";
			sum=max(sum,L[b[i].l][j]+R[b[i].r][b[i].t-j]);
		}
		
		ans[b[i].id]=sum;
	}
//	cout<<"\n";

	
	solve(l,mid,ql,nql);
	solve(mid+1,r,nqr,qr);
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>h[i];
	for(int i=1;i<=n;i++)cin>>w[i];
	for(int i=1;i<=m;i++){
		Q[i].id=i;
		cin>>Q[i].l>>Q[i].r>>Q[i].t;
	}
	solve(1,n,1,m);
	for(int i=1;i<=m;i++)cout<<ans[i]<<"\n";
}

```
