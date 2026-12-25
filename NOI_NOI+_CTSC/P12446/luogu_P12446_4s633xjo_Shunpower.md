构式交互题，很难啊我觉得。

考虑我们如何获得区间 $[1,n]$ 的最大值位置：我们只需要按照次大值分治下去造笛卡尔树就行了，使用询问 $[l,mid]$ 或者 $[mid,r]$ 的方式，判断下标是否是 $mid$ 就能简单地获得最大值的方向，回溯上来就行。

然后考虑对最大值再造一次笛卡尔树，问题是我们又怎么获得新的区间的最大值。考虑一个聪明的办法，询问区间 $[l,mid]$ 获得的直接就是 $[l,mid)$ 的次大值，右侧同理，于是我们又可以造出最大值笛卡尔树。

现在我们已经花费了 $2n$（笛卡尔树一个 $n$，获得最大值是每个点两次询问，至多 $\frac{n}{2}$ 个点），考虑查询 $[a,b]$ 怎么办。可以发现整个问题几乎是不可合并的，所以我们不能用笛卡尔树的朴素合并办法来查次大值。考虑笛卡尔树的性质：$[a,b]$ 的最大值就在 $a,b$ 这两个点的 LCA 上。那么考虑次大值其实就是 $[a,mid)$ 和 $(mid,b]$ 中的最大值的最大值。显然这个值也一定在 $mid-1$ 和 $mid+1$ 到这里的路径上。所以我们的操作指南应该是把询问“挂”在 $mid$ 上（实际上是预处理所有询问的答案），然后查询的时候直接查表。

考虑这种“挂”的操作需要我们求出 $mid-1$ 和 $mid+1$ 到 $mid$ 这两条路径的序关系，这样我们查询的时候可以直接查序上第一个在 $[a,b]$ 区间中的位置。显然考虑归并两条链。

考虑怎么查询两条路径两个元素 $x,y(p_x<p_y)$ 之间的大小关系。容易发现，若 $[x,y]$ 中存在一个数介于 $p_x,p_y$ 之间，那么一定有一方不在到 $mid-1$ 或 $mid+1$ 的路径上，因为这两个点和 $mid$ 贴死，如果中间有一个数更大，那么我们一定会经过那个数，并从那个数向中间靠拢，而不是分开；若 $[x,y]$ 中存在一个数比 $p_x,p_y$ 都大就更不合理了。

于是我们只需直接查询 $[x,y]$ 就能获得次大值，即两者中较大的一个。

然后考虑证明归并排序的询问次数正确。因为归并排序本身是 $\mathcal O(n)$ 的，我们只需考虑所有归并排序的链的长度和。显然每个点至多在它左右第一个比它大的点作为根产生的链中产生贡献，所以链的长度和是 $2n$。

总次数刚好 $4n$，实际上显然完全跑不满。

用单调栈可以更简单地理解。

实现时注意到 $mid-1$ 一定是 $mid$ 的前驱，$mid+1$ 一定是 $mid$ 的后继，可以把找路径写得更方便。

```cpp
int n;
int a[N];
int getcm(int l,int r){
	if(l>=r) return 0;
	cout<<"? "<<l<<" "<<r<<endl;
	int x;
	cin>>x;
	return x;
}
int getmax(int l,int r){
	if(l==r) return l;
	int cm=getcm(l,r);
	int lcm=getcm(l,cm);
	if(cm==lcm) return getmax(l,cm-1);
	else return getmax(cm+1,r);
}
int mx[N],ls[N],rs[N];
int f[N];
int rt;
int tot;
int dir[N];
int lf[N];
int q;
void build(int &p,int l,int r){
	if(l>r) return;
	if(!p) tot++,p=tot;
	lf[mx[p]]=tot;
	if(l==r) return;
	mx[tot+1]=getcm(l,mx[p]);
	build(ls[p],l,mx[p]-1);
	mx[tot+1]=getcm(mx[p],r);
	build(rs[p],mx[p]+1,r);
	dir[p]=(!ls[p]||!rs[p]?(ls[p]|rs[p]):getcm(mx[ls[p]],mx[rs[p]]));
	f[ls[p]]=f[rs[p]]=p;
}
vector <int> srt[N];
int LCA(int u,int v){
	u=lf[u],v=lf[v];
	vector <int> p1,p2;
	do{
		p1.pb(u);
		u=f[u];
	}while(u);
	do{
		p2.pb(v);
		v=f[v];
	}while(v);
	int ans;
	do{
		ans=p1.back();
		p1.pop_back(),p2.pop_back();
	}while((!p1.empty()&&!p2.empty())&&p1.back()==p2.back());
	return ans;
}
void init(int x){
	vector <int> lp,rp;
	int r=ls[x];
	while(r){
		lp.pb(r);
		r=rs[r];
	}
	int l=rs[x];
	while(l){
		rp.pb(l);
		l=ls[l];
	}
	int lpo=0,rpo=0;
	while(lpo!=lp.size()&&rpo!=rp.size()){
		if(getcm(mx[lp[lpo]],mx[rp[rpo]])==mx[lp[lpo]]){
			srt[x].pb(lp[lpo]);
			lpo++;
		}
		else{
			srt[x].pb(rp[rpo]);
			rpo++;
		}
	}
	while(lpo<lp.size()) srt[x].pb(lp[lpo]),lpo++;
	while(rpo<rp.size()) srt[x].pb(rp[rpo]),rpo++;
}
int main(){
#ifdef Shun
	freopen(".in","r",stdin);
	freopen(".out","w",stdout);
#endif
	cin>>n;
	int md=getmax(1,n);
	mx[1]=md;
	build(rt,1,n);
	fr1(i,1,n) init(i);
	cout<<"!"<<endl;
	cin>>q;
	while(q--){
		int u,v;
		cin>>u>>v;
		int lca=LCA(u,v);
		for(auto i:srt[lca]){
			if(u<=mx[i]&&mx[i]<=v){
				cout<<mx[i]<<endl;
				break;
			}
		}
	}
	ET;
}
//ALL FOR Zhang Junhao.
```
