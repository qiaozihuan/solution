和 [P3295](https://www.luogu.com.cn/problem/P3295) 的[这种做法](https://www.luogu.com.cn/article/bx7f0epi)很像。

一次操作可以把一个位置转移到另一个位置，这两个位置就是可以相互到达的。每次操作就是把两个区间里的每对对应位置一一合并，询问就是查询位置所在连通块中的最大最小值。

可以用并查集做，但是太暴力了。我们的时间浪费在了把已经在同一个连通块里的位置合并，如果省去这些多余操作复杂度就正确了。

考虑跳过那些已经在同一个块中的对。如果两个区间每个位置所在连通块的编号一一对应相同，这两个区间对应位置都已经连通了。（比如说一个所在连通块编号为 ```1 2 3 2 1 2 3``` 的情况，区间 $[1,3]$ 和 $[5,7]$ 已经对应连通）

现在要判断两个区间的连通块编号是否对应相同，可以用哈希判断，编号需要修改，用线段树或树状数组维护区间哈希值即可。

那么我们在区间合并的时候，可以用类似于线段树的结构一层层往下划分，每次扔掉已经对应相等的部分。找到需要合并的对应位置时，并查集启发式合并，并修改对应哈希值。

每个位置都只被合并 $\log n$ 次，再算上哈希的时间，总时间复杂度是 $O(q \log^2 n)$ 的。
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll base=131,mod=1e9+7;
const int N=2e5+10;
int n,q,op,x,y,len;
int fa[N],mn[N],mx[N];
vector<int>st[N];
ll tr[N],pw[N];
void add(int x,int y){
	for(int i=x;i<=n;i+=(i&-i)) (tr[i]+=y)%=mod;
}
ll query(int x){
	if(x==0) return 0;
	ll s=0;
	for(int i=x;i;i-=(i&-i)) (s+=tr[i])%=mod;
	return s;
}
ll query(int l,int r){ 
	return (query(r)-query(l-1)+mod)%mod*pw[n-r]%mod;
}//树状数组维护区间哈希值 
void Merge(int x,int y){
	int ax=fa[x],ay=fa[y];
	if(ax!=ay){
		if(st[ax].size()>st[ay].size()) swap(ax,ay);
		for(int u:st[ax]){//并查集启发式合并 
			add(u,(ay-ax+mod)%mod*pw[u]%mod);
			fa[u]=ay,st[ay].push_back(u);
		}
		mx[ay]=max(mx[ay],mx[ax]);
		mn[ay]=min(mn[ay],mn[ax]);
		st[ax].clear();
	}
}
void merge(int l1,int r1,int l2,int r2){//往下找位置合并 
	if(query(l1,r1)==query(l2,r2)) return ;
	if(l1==r1){Merge(l1,l2);return ;}
	int mid=(l1+r1)/2;
	merge(l1,mid,l2,l2+mid-l1);
	merge(mid+1,r1,l2+mid-l1+1,r2);
}
int main(){
   	cin>>n>>q;
   	pw[0]=1;
   	for(int i=1;i<=n;i++) pw[i]=pw[i-1]*base%mod;
   	for(int i=1;i<=n;i++){
   		fa[i]=mn[i]=mx[i]=i,st[i].push_back(i);
   		add(i,pw[i]*fa[i]%mod);
	}
   	while(q--){
   		scanf("%d%d",&op,&x);
   		if(op==1) printf("%d %d\n",mn[fa[x]],mx[fa[x]]);
   		else{
   			scanf("%d%d",&y,&len);
   			merge(x,x+len-1,y,y+len-1);
		}
    }
	return 0;
}
```
