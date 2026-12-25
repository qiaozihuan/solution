# Dizalo
## 思路
首先，如果 $i$ 会在除了他的楼层出去的话，那么此时必然 $[i+1,n]$ 中有人的楼层比他小。$[i+1,n]$ 中最小楼层的人为 $p$，所以 $p$ 前面的数回来时会按照从升序回来，避免多余的进出。

所以，我们一个数当且仅当他为后缀最小值时，他前面的比他大的数才会额外出去一次。

这道题删除的时候不好维护，我们考虑从后往前做，当作加入一个数。

令当前加入的数的位置为 $pos_{i}$，那么加入的值为 $a_{pos_{i}}$。

如果查询 $[pos,n]$ 中当前在序列中的数中的最小值比当前数小的话，那么 $a_{pos}$ 就不可能为后缀最小值，所以此时他带来的贡献就为在 $pos$ 后面的后缀最小值个数。

否则的话，他就是其中一个后缀最小值，那么我们就要把那些比在他前面并且是后缀最小值并且比他大的值从后缀最小值集合中删去。

并且根据后缀最小值的定义我们可以知道，我们在 set 中的位置是单增的，那么他们本身在 $a$ 中的位置也是单增的，所以我们删除的时候就可以维护一个迭代器向前找。

删去的同时，我们要减去他的代价，具体的，因为在此之前他是后缀最小值，所以他后面的数都会是比他大的。那么他带来的代价就只能是他前面的比他大的数。具体来说：就是总的比他大数的个数减去在他后面的数。
## 代码
```c++
#include<bits/stdc++.h>
#define endl '\n'

using namespace std;

const int N=2e5+10;

typedef long long ll;
typedef pair<int,int> pii;

const int INF=0x3f3f3f3f;

int n,q;
int a[N];

int lowbit(int x){
	return x&(-x);
}//end

struct node{
	int tr[N];	
	void adda(int x,int c){
		for(int i=x;i<=n;i+=lowbit(i)) tr[i]+=c;
	}
	void add(int x,int c){
		for(int i=x;i;i-=lowbit(i)) tr[i]+=c;
	}
	void addc(int x,int c){
		for(int i=x;i;i-=lowbit(i)) tr[i]=min(tr[i],c);
	}
	int querya(int x){
		int res=0;
		for(int i=x;i;i-=lowbit(i)) res+=tr[i];
		return res;
	}
	int query(int x){
		int res=0;
		for(int i=x;i<=n;i+=lowbit(i)) res+=tr[i];
		return res;
	}
	int queryc(int x){
		int res=n+1;
		for(int i=x;i<=n;i+=lowbit(i)) res=min(res,tr[i]);
		return res;
	}
}ca,cb,cc,cd,ce;
//ca 存的是1-i的没被删的个数
//cb 存的是数值 1-n 中，所对应的位置没被删的数
//cc 存的是i-n中的后缀最小值
//cd 存的是后缀最小值的权值在i-n的个数
//ce 存的是后缀最小值的位置在i-n的个数 

int calc(int x){
	return cb.query(a[x] + 1) - (ca.querya(n) - ca.querya(x));
}//end

int t[N],pos[N];
ll ans[N];

set<int> s;//后缀最小值的集合  

int main(){
//	freopen("dizalo.in","r",stdin);
//	freopen("dizalo.out","w",stdout);

	ios::sync_with_stdio(0);
	
	cin>>n>>q;
	
	for(int i = 1; i <= n; i++){
		cin>>a[i];
		t[i]=q+1;
	}
	
	memset(cc.tr,INF,sizeof cc.tr);
	for(int i = 1; i <= q; i++){
		cin>>pos[i];
		t[pos[i]]=i;
	}
	
	for(int i = 1; i <= n; i++)
		if(t[i] == q + 1){
			ca.adda(i,1); cb.add(a[i],1); 
			cc.addc(i,a[i]);
		}
	
	for(int i = 1; i <= n; i++){
		if(t[i]==q+1&&cc.queryc(i) == a[i]){
			ans[q]+=calc(i);
			s.insert(i);
			cd.add(a[i],1);
			ce.add(i,1);
		}
		if(t[i]==q+1) ans[q]++;
	}
	
	for(int i=q-1;i>=0;i--){
		ans[i]=ans[i + 1] + 1; 
		if(cc.queryc(pos[i + 1])>=a[pos[i + 1]]){
			ans[i]+=calc(pos[i + 1]);
			auto it=s.lower_bound(pos[i + 1]);
			if(it!=s.begin()){
				it--; 
				while(it != s.begin() && a[(*(it))] > a[pos[i + 1]]){
					auto p = it;
					p--;
					cd.add(a[(*(it))], -1);
					ce.add((*(it)), -1);
					ans[i]-=calc((*(it)));
					s.erase(it);
					it=p;
				}
				if(a[(*(it))]>a[pos[i + 1]]) {
					cd.add(a[(*(it))], -1);
					ce.add((*(it)), -1);
					ans[i]-=calc((*(it)));
					s.erase(it);
				}
			}
			s.insert(pos[i + 1]);
			cd.add(a[pos[i + 1]], 1);
			ce.add(pos[i + 1], 1);
		} 
		else {
			ans[i]+=ce.query(pos[i+1])-cd.query(a[pos[i + 1]]);
		}
		ca.adda(pos[i + 1], 1);
		cb.add(a[pos[i + 1]], 1);
		cc.addc(pos[i + 1], a[pos[i + 1]]);
	}
	
	for(int i = 0; i<= q; i++) cout<<ans[i]<<" "; 
	
	return 0;
	
	return 0;
}//end
```
