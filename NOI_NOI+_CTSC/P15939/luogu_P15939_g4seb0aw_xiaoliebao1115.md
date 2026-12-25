不难的题，切掉了。

首先有如下贪心。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,q,k;
const int nn=5e5+5;
int a[nn];
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q>>k;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		if(i%2==0) a[i]=-a[i];
	}
	while(q--){
		int l,r;
		cin>>l>>r;
		int s=0,res=0;
		for(int i=l;i<=r;i++){
			if(a[i]>0){
				res+=(s+a[i])/k;
				s=(s+a[i])%k;
			}
			else s=max(s+a[i],0ll);
		}
		cout<<res<<"\n";
	}
	return 0;
}
```
我们发现当代码中的 $s=0$ 的时候实际上前面部分已经对后面部分没影响了，感觉这很像某个 [pkuwc D2T2](https://qoj.ac/contest/1896/problem/9679)。

下文中将偶数位的 $a_i$ 取反。

注意到若 $s$ 始终不小于 $0$，则答案的增加量就是区间 $a_i$ 的和 $S$ 去除以 $k$，得到 $\lfloor\frac{S}{k}\rfloor$，留给后面的 $s$ 是 $S\bmod k$。

记 $sum_i$ 表示 $a$ 的前缀和模 $k$ 的值。

考虑对于一个 $i$ 求出一个 $j\ge i$，满足 $i\sim j-1$ 的和模 $k$ 的值比 $-a_i$ 小，且 $j$ 是满足条件的东西当中最小的。容易列出关系式，并推导出对于一个 $j$，合法的 $sum_{i-1}$ 的取值区间，具体可以见代码注释。

那么从 $n$ 扫到 $1$，每次在 ODT 上做区间覆盖，然后单点查询即可。

我们记 $nxt_{i,0}=j+1$。

考虑倍增求解，$nxt_{i,j}$ 表示在 $i$ 向后跳了 $2^j$ 次在哪，并且记录贡献 $val_{i,j}$，询问直接倍增即可，就做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define fi first
struct node{
	int l,r;
	mutable int v;
};
struct cmp{
	inline bool operator()(const node &l1,const node &l2) const{
		return l1.l<l2.l;
	}
};
set<node,cmp> s;
auto split(int pos){
	auto it=s.lower_bound({pos,0,0});
	if(it!=s.end()&&it->l==pos) return it;
	it--;
	int l=it->l,r=it->r,v=it->v;
	s.erase(it);
	s.insert({l,pos-1,v});
	return s.insert({pos,r,v}).fi;
}
int n,q,k;
inline void assign(int l,int r,int v){
	l=max(l,0ll),r=min(r,k-1);
	if(l>r) return ;
	auto itr=split(r+1),itl=split(l);
	s.erase(itl,itr);
	s.insert({l,r,v});
}
inline int query(int x){
	auto it=prev(s.upper_bound({x,0,0}));
	return it->v;
}
const int nn=5e5+5;
int a[nn],nxt[nn][21],val[nn][21];
int sum[nn],prv[nn];
int gsum(int l,int r){return (prv[r]-prv[l-1])/k;}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q>>k;
	s.insert({0,k-1,n+1});
	for(int i=1;i<=n;i++){
		cin>>a[i];
		if(i%2==0) a[i]=-a[i];
		sum[i]=((sum[i-1]+a[i])%k+k)%k;
		prv[i]=prv[i-1]+a[i];
	}
	//[i,j]  限制条件 (s[j-1]-s[i-1]+k)%k<=-a[i] 
	//Case 1   s[i-1]<=s[j-1]   s[j-1]-s[i-1]<=-a[i]    s[j-1]+a[i]<=s[i-1]<=s[j-1]
	//Case 2   s[i-1]>s[j-1]   s[j-1]-s[i-1]+k<=-a[i]    s[j-1]+k+a[i]<=s[i-1]>s[j-1]
	for(int i=n;i>=1;i--){
		if(i%2==0){
			assign(sum[i-1]+a[i],sum[i-1],i);
			assign(max(sum[i-1]+k+a[i],sum[i-1]+1),k-1,i);
		}
		nxt[i][0]=query(sum[i-1])+1;
		val[i][0]=gsum(i,nxt[i][0]-2);
	}
	for(int k=0;k<=20;k++) nxt[n+1][k]=nxt[n+2][k]=n+2;
	for(int k=1;k<=20;k++){
		for(int i=1;i<=n;i++){
			nxt[i][k]=nxt[nxt[i][k-1]][k-1];
			val[i][k]=val[i][k-1]+val[nxt[i][k-1]][k-1];
		}
	}
	while(q--){
		int l,r,res=0;
		cin>>l>>r;
		for(int i=20;i>=0;i--){
			if(l>r) break;
			if(nxt[l][i]<=r+1){
				res+=val[l][i];
				l=nxt[l][i];
			}
		}
		if(l<=r) res+=gsum(l,r);
		cout<<res<<"\n";
	}
	return 0;
}
```
