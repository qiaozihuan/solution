什么东西，动态维护排列，跟我的 fhq 说去吧。（只有单点增删操作）

## solution

按值排序，每次加点时，把 $i-k$ 的位置处删去，加入 $i$ 位置的值，平衡树增删点基本操作。

我们要求相对位置和相对值大小，考虑懒标记或者将其中一个变成固定值，相对位置可以表示成当前序列位置减去左端点位置形式，所以平衡树直接维护用当前位置序列这个固定值就行了，不需要懒标记进行区间修改，根节点查出来的值减去另一部分即可，另一部分值是好算的，在你的哈希进制下，你所减去的相当于长度为 $k$ 的连续数字 $1$ 的段乘上左端点位置。

这就做完了，比线段树的懒标记下传好写，复杂度是$O(n\log k)$ 的（线段树也能用这种方法，但是复杂度会变成 $O(n\log n)$ 的）

## code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e6+9,inf=1e9;
int k,m,n;
#define ull unsigned long long
unordered_map<ull,int> mm;
int root,pos[N],zhan[N];
ull Has[N],kl;
struct node{
	int ls,rs,pri,siz,id,lasy,sum;
	ull val;
}t[N];
int cnt,all=0;
inline int New(int val,int vall)
{
	t[++cnt].pri=rand();
	t[cnt].id=vall;
	t[cnt].ls=t[cnt].rs=0;
	t[cnt].siz=1;
	t[cnt].val=vall;
	t[cnt].sum=val;
	return cnt;
}
inline void push_up(int u)
{
	t[u].val=t[t[u].ls].val+Has[t[t[u].ls].siz]*t[u].id+Has[t[t[u].ls].siz+1]*t[t[u].rs].val;
	t[u].siz=t[t[u].ls].siz+t[t[u].rs].siz+1;
}
inline int merge(int L,int R)
{
	if(L==0||R==0) return L+R;
	if(t[L].pri>t[R].pri){
		t[L].rs=merge(t[L].rs,R); push_up(L); return L;
	}
	else{
		t[R].ls=merge(L,t[R].ls); push_up(R); return R;
	}
}
inline void spilt(int u,int &L,int &R,int val)
{
	if(u==0){ L=R=0; return ;}
	if(t[u].sum<=val){
		L=u; spilt(t[u].rs,t[u].rs,R,val);
	} else{
		R=u; spilt(t[u].ls,L,t[u].ls,val);
	}
	push_up(u);
}
vector<int> vv[N];
inline void print(ull vall)
{
	if(mm[vall])
	{
		int pos=mm[vall];
		for(int v:vv[pos])
			cout<<v<<' ';
		exit(0);
	}
}
signed main()
{
	srand(time(0));
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>k>>m>>n;
	Has[0]=1;
	for(int i=1;i<=k;i++)
		Has[i]=Has[i-1]*131;
	for(int i=1;i<=k;i++){
		kl=kl+Has[i-1];
	}
	for(int i=1;i<=m;i++)
	{
		ull hass=0;
		for(int j=1;j<=k;j++)
		{
			int kk;
			cin>>kk;
			pos[kk]=j;
			vv[i].emplace_back(kk);
		}
		for(int j=k;j>=1;j--)
			hass=hass*131+pos[j];
		mm[hass]=i;
	}
	for(int i=1;i<=k;i++)
	{
		int L,R,val;
		cin>>val;
		zhan[i]=val;
		spilt(root,L,R,val);
		root=merge(merge(L,New(val,i)),R);;
	}
	print(t[root].val);
	for(int i=k+1;i<=n;i++)
	{
		int poss=zhan[i-k],val;
		cin>>val;
		int L,Mid,R;
		spilt(root,L,R,poss);
		spilt(L,L,Mid,poss-1);
		root=merge(L,R);
		zhan[i]=val;
		spilt(root,L,R,val);
		root=merge(merge(L,New(val,i)),R);
		print(t[root].val-kl*(i-k));
	}
	cout<<0;
	return 0;
}
```
