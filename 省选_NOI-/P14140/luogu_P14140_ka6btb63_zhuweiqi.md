一个位置能计入答案当且仅当区间内在它前面且比它小的数少于 $k$ 个，发现右端点往右移动时前面的贡献不会改变，于是考虑扫描线：对当前指针 $r$，维护每个 $l$ 的答案，我们找到最小的位置 $pos$，使得其到 $r$ 之间的小于 $a_r$ 的数小于 $k$ 个，然后将 $l\in[pos,r]$ 都加上一（即为当前位置的贡献）。$pos$ 可以离线预处理，将 $a_i$ 从小到大加入然后在树状数组上二分即可。时间复杂度为 $O(n\log n)$，而且常数很小。

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x&(-x)
using namespace std;
const int N=1e6+5;
struct node{int l,r,ans,idx;}p[N];
int n,m,q,a[N],t1[N],t2[N],pos[N],mat[N];
vector<pair<int,int>> v[N];
void add(int x,int z,int *a){for(;x<=n;x+=lowbit(x)) a[x]+=z;}
int ask(int x,int *a){
	int ans=0;
	for(;x;x^=lowbit(x)) ans+=a[x];
	return ans;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=n;i++) cin>>a[i],mat[a[i]]=i;
	for(int i=1;i<=n;i++){
		int x=mat[i],nw=ask(x,t1),nx=0,nc=0;
		if(nw<m) pos[x]=1;
		else {
			for(int j=20;j>=0;j--) if(nx+(1<<j)<=x && nw-t1[nx+(1<<j)]-nc>=m) nc+=t1[nx+(1<<j)],nx+=(1<<j);
			pos[x]=nx+2;
		}
		add(x,1,t1);
	}
	for(int i=1;i<=q;i++){
		cin>>p[i].l>>p[i].r;
		v[p[i].r].push_back({p[i].l,i});
	}
	for(int r=1;r<=n;r++){
		add(pos[r],1,t2);add(r+1,-1,t2);
		for(auto it:v[r]) p[it.second].ans=ask(it.first,t2);
	}
	for(int i=1;i<=q;i++) cout<<p[i].ans<<"\n";
    return 0;
}
```
