$2026$ 年 $11$ 月 $12$ 日：修改两处笔误。

题意已经够简洁了不再赘述。

思路：

考虑一个神秘技巧：$\min\limits_{i=l}^{r}a_i = \sum\limits_{v\ge 1,i\in{[l,r]}}[a_i\ge v]$。

令 $\operatorname{F}(x,k)=\sum\limits_{i=1}^{x-k+1}(\min\limits_{j=i}^{i+k-1}a_j)=\sum\limits_{i=1}^{x-k+1}\sum\limits_{v\ge 1}[a_i\ge v]$。那么一组询问 $(l,r,k)$ 就拆成了 $\operatorname{F}(r,k)-\operatorname{F}(l+k-2,k)$。

一个 $v$ 对一个询问有贡献，那么这个区间所有数都不小于 $v$。把 $\ge v$ 的数看做 $1$，其余数看做 $0$，那么询问的区间被一段连续 $1$ 覆盖则 $v$ 对其有贡献。可以放入图上体会一下，以 $i$ 为 $x$ 轴，$a_i$ 为 $y$ 轴，$v$ 增大每一层会有部分点 $i$ 变高。发现其实对于覆盖一个区间的连续段就是一个矩形。

这启示我们可以对于多个 $v$ 合并为一个矩形。我们求出区间最小值是 $a_i$ 的最大区间，可以用单调栈求出边界，令 $L_i$ 为左边界，$R_i$ 为右边界，那么表示的 $v$ 的取值范围就是 $[\max(a_{L_i-1},a_{R_i+1})+1,a_i]$。

我们就把问题转换为了有若干带权区间，问与区间 $[1,x]$ 的交集的贡献之和为多少，每个区间的权值就是表示的 $v$ 的个数。

考虑什么情况下会产生贡献：
1. $R_i\le x$，那么整个区间对 $[1,x]$ 都有贡献。
2. $L_i \le x \lt R_i$，只有一部分对 $[1,x]$ 有贡献。
3. $x \lt L_i$，无贡献。

令区间 $i$ 长度为 $len_i$。对于第一种情况，贡献为 $t_i\times \max(0,len_i-k+1)$。对于第二种情况，贡献为 $t_i\times \max(0,x-L_i-k+2)$。

考虑如何快速计算：
1. 对于第一种情况，贡献为 $t_i\times len_i-t_i\times (k-1)$，那么我们正着遍历一遍，加入右端点为 $x$ 的区间，用两个树状数组分别维护 $len_i\ge k$ 的 $t_i\times len_i$ 和 $t_i$ 的和即可。
2. 对于第二种情况，贡献为 $t_i\times(x-k+2)-t_i\times L_i$，那么我们反着遍历一遍，加入右端点为 $R_i+1$ 的区间，同样用两个树状数组维护 $L_i\le x-k+1$ 的 $t_i\times L_i$ 和 $t_i$ 的和并删去左端点为 $x$ 的区间。

然后我们就做完了这道题。时间复杂度 $\mathcal{O}((n+q)\log n)$。

~~故意~~写成数据删除的代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define IOS ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
#define endl '\n'
const int N=1e5+5;
#define ll long long
int n,q,a[N];
int sta[N],top;
int lst[N],nxt[N];
struct segment{
	int l,r,t;
	int len;
}ns[N];
ll sum[N],sumt[N];
ll res[N];
vector<pair<int,int> >Add[N],Del[N];
vector<int>seg[N],dseg[N];
inline int lowbit(int x){return x&(-x);}
inline void update(int x,ll k){
	while(x<=n)sum[x]+=k,x+=lowbit(x);
	return;
}
inline void updatet(int x,ll k){
	while(x<=n)sumt[x]+=k,x+=lowbit(x);
	return;
}
inline ll query(int x){
	ll res=0;
	while(x)res+=sum[x],x-=lowbit(x);
	return res;
}
inline ll queryt(int x){
	ll res=0;
	while(x)res+=sumt[x],x-=lowbit(x);
	return res;
}
inline void solve(){
	cin>>n>>q;
	for(int i=1;i<=n;++i)cin>>a[i];
	for(int i=1;i<=n;++i){
		nxt[i]=n+1;
		while(top&&a[sta[top]]>=a[i])nxt[sta[top--]]=i;
		sta[++top]=i;
	}
	for(int i=n;i>=1;--i){
		while(top&&a[sta[top]]>a[i])lst[sta[top--]]=i;
		sta[++top]=i;
	}
	for(int i=1;i<=n;++i){
		ns[i].l=lst[i]+1;ns[i].r=nxt[i]-1;
		ns[i].t=a[i]-max(a[lst[i]],a[nxt[i]]);
		ns[i].len=ns[i].r-ns[i].l+1;
		seg[ns[i].r].push_back(i);
		dseg[ns[i].l-1].push_back(i);
	}
	for(int i=1,l,r,k;i<=q;++i){
		cin>>l>>r>>k;
		if(r-l+1>=k){
			Del[l+k-2].push_back({k,i});
			Add[r].push_back({k,i});
		}
	}
	for(int i=1;i<=n;++i){
		for(vector<int>::iterator it=seg[i].begin();it!=seg[i].end();++it)
			update(ns[*it].len,1ll*ns[*it].t*(1ll*ns[*it].len)),
			updatet(ns[*it].len,ns[*it].t);
		for(vector<pair<int,int> >::iterator it=Del[i].begin();it!=Del[i].end();++it)
			res[it->second]-=(query(n)-query(it->first-1)-1ll*(it->first-1)*(queryt(n)-queryt(it->first-1)));
		for(vector<pair<int,int> >::iterator it=Add[i].begin();it!=Add[i].end();++it)
			res[it->second]+=(query(n)-query(it->first-1)-1ll*(it->first-1)*(queryt(n)-queryt(it->first-1)));
	}
	for(int i=1;i<=n;++i)sum[i]=sumt[i]=0;
	for(int i=n-1;i>=1;--i){
		for(vector<int>::iterator it=seg[i+1].begin();it!=seg[i+1].end();++it)
			update(ns[*it].l,1ll*ns[*it].l*(1ll*ns[*it].t)),
			updatet(ns[*it].l,ns[*it].t);
		for(vector<pair<int,int> >::iterator it=Del[i].begin();it!=Del[i].end();++it)
			res[it->second]-=((i-it->first+2ll)*queryt(i+1-it->first)-1ll*query(i+1-it->first));
		for(vector<pair<int,int> >::iterator it=Add[i].begin();it!=Add[i].end();++it)
			res[it->second]+=((i-it->first+2ll)*queryt(i+1-it->first)-1ll*query(i+1-it->first));
		for(vector<int>::iterator it=dseg[i].begin();it!=dseg[i].end();++it)
			update(ns[*it].l,-1ll*ns[*it].l*(1ll*ns[*it].t)),
			updatet(ns[*it].l,-ns[*it].t);
	}
	for(int i=1;i<=q;++i)cout<<res[i]<<endl;
	return;
}
int main(){
	IOS;
	int _=1;
	while(_--)solve();
	return 0;
}
/*
华风夏韵，洛水天依！ 
*/
```
[记录](https://www.luogu.com.cn/record/291125329)。
