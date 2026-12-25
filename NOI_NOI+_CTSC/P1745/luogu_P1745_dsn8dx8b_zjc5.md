[题目链接](https://www.luogu.com.cn/problem/P1745)

为何评紫？

设 $a_i=v_i^0\times4+v_i^1\times2+v_i^2$。

那么对于 $a_i=a_j$，可以加入 $i\to j,j\to i$ 两条限制保证它们相等。

那么剩下 $a$ 最多 $7$ 种，它们之间能形成的限制的数量也很少，将它们都加入答案，可以发现这样的限制一定是最强的。

不合法也很好判，将每种值都试一次，检查是否只有输入的三种符合条件。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define fi first
#define se second
#define pb push_back
typedef vector<int>vint;
typedef pair<pair<int,int>,pair<int,int> >ppp;
const int N=55;
int n;
int a[N];
int ps[8];
vector<ppp>ans,xz;
int cnt;
int d[8];
void add(ppp k){
	if(ps[k.fi.se]&&ps[k.se.se]){
		ans.pb({{k.fi.fi,ps[k.fi.se]},
				{k.se.fi,ps[k.se.se]}});
		xz.pb(k);
	}
}
bool in(int a,int b){
	return (a&b)==a;
}
void dfs(int now){
	if(now==8){
		int fl=1;
		for(ppp k:xz){
			if(!in(d[k.fi.se]^(k.fi.fi*7),
				d[k.se.se]^(k.se.fi*7))){
				fl=0;
				break;
			}
		}
		cnt+=fl;
		return ;
	}
	if(!ps[now]) {
		dfs(now+1);
		return ;
	}
	for(int i=0;i<8;i++){
		d[now]=i;
		dfs(now+1);
	}
}
signed main(){
	cin>>n;
	for(int i=0;i<3;i++){
		for(int j=1;j<=n;j++){
			int v;cin>>v;
			a[j]|=(v<<i);
		}
	}
	for(int i=1;i<=n;i++){
		if(ps[a[i]]){
			ans.pb({{0,ps[a[i]]},{0,i}});
			ans.pb({{0,i},{0,ps[a[i]]}});
		}
		ps[a[i]]=i;
	}
	for(int i=0;i<8;i++)
		for(int j=i;j<8;j++)if(in(i,j)){
			add({{0,i},{0,j}});
			add({{1,i^7},{0,j}});
			add({{0,i},{1,j^7}});
			add({{1,i^7},{1,j^7}});
		}
	dfs(0);
	if(cnt!=27){
		puts("-1");
		return 0;
	}
	cout<<ans.size()<<"\n";
	for(ppp k:ans){
		if(k.fi.fi) cout<<"!";
		cout<<"x"<<k.fi.se;
		cout<<" -> ";
		if(k.se.fi) cout<<"!";
		cout<<"x"<<k.se.se<<"\n";
	}
	return 0;
}
```
