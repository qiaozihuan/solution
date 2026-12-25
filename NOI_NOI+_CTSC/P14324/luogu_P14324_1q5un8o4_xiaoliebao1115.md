简单题，不知道标签动态规划优化是何意味？

## sol

考虑直接贪心。

注意到每次只会选择比两边都低的向上修改，否则一定得先修改两边。

于是维护若干个 $h$ 相等的连续段，每一个段维护三个信息，高度 $h$，数量 $cnt$，整个段总的向上修改的总和 $s$。

知道这些信息，计算这个段最多上升到哪里是 trival 的，前提是不超过两边，最左右两边那个段要特殊计算。

如果上升到的高度等于了两边，就把两边合并起来，用链表维护即可，每次用队列维护满足比两边低且还没有 check 过的所有位置。

显然如果当前向上修改是劣的，那么如果向上修改更多也是劣的，所以做法没问题。

时间复杂度 $O(n)$。

## code
可能有一些 dirty work。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,c;
const int nn=5e6+5;
int prv[nn],nxt[nn];
struct node{
	int cnt,h,s;
};
node x[nn];
int tot;
queue<int> q;
const int inf=1e9;
int ans;
inline void merge1(int i){
	x[i].cnt+=x[prv[i]].cnt;
	x[i].s+=x[prv[i]].s;
	nxt[prv[prv[i]]]=i,prv[i]=prv[prv[i]];
}
inline void merge2(int i){
	x[i].cnt+=x[nxt[i]].cnt;
	x[i].s+=x[nxt[i]].s;
	prv[nxt[nxt[i]]]=i,nxt[i]=nxt[nxt[i]];
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>c;
	for(int i=1;i<=n;i++){
		int h;
		cin>>h;
		if(tot==0||x[tot].h!=h) x[++tot]={1,h,0};
		else x[tot].cnt++;
	}
	for(int i=1;i<=tot;i++) prv[i]=i-1,nxt[i]=i+1;
	x[0].h=x[tot+1].h=inf;
	for(int i=1;i<=tot;i++){
		if(x[i-1].h>x[i].h&&x[i+1].h>x[i].h) q.push(i);
	}
	for(int i=2;i<=tot;i++) ans+=abs(x[i-1].h-x[i].h)*c;
	while(!q.empty()){
		int i=q.front();
		q.pop();
		if(prv[i]==0&&nxt[i]==tot+1) break;
		int s=x[i].s,cnt=x[i].cnt;
		int mx,sl=2;
		if(prv[i]==0) sl--;
		if(nxt[i]==tot+1) sl--;
		if((sl*c-cnt-2*s)%(2*cnt)==0) mx=(sl*c-cnt-2*s)/(2*cnt)-1;
		else mx=(sl*c-cnt-2*s)/(2*cnt);
		mx=mx+1+x[i].h;
		mx=min(mx,min(x[prv[i]].h,x[nxt[i]].h));
		if(2*s+cnt-sl*c<0&&mx>x[i].h){
			ans+=(2*s-sl*c+cnt)*(mx-x[i].h)+cnt*(mx-x[i].h-1)*(mx-x[i].h);
			x[i].s+=(mx-x[i].h)*cnt;
			x[i].h=mx;
			bool p=false;
			if(x[prv[i]].h==x[i].h) merge1(i),p=true;
			if(x[i].h==x[nxt[i]].h) merge2(i),p=true;
			if(p) q.push(i);
		}
	}
	cout<<ans<<endl;
	return 0;
}
```
