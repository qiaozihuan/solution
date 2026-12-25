无脑做法。

考虑离线，从右往左扫一遍，维护当前还活着的棋子集合。

假设有一个活着的棋子在 $x$，不能动的棋子在 $a_i$，那么跳完之后它就会在 $2a_i-x$ 的地方，那么它还活着的条件就是 $2a_i-x>a_{i-1}$。

我们用一个 set 维护当前所有还活着的棋子位置，弄一个全局加和全局乘 $1$ 或 $-1$ 的标记，插入一个坐标的时候需要对标记逆运算一下再插入，然后每次取出的时候计算一下标记的贡献即可读取真实位置。

因为每个棋子只会死一次，所以我们只需要快速找到那些死掉的棋子即可，因为真实位置是有单调性的，所以根据乘法标记从前或者从后一个一个枚举，判断这个棋子是否或者，死掉了就删掉，这样做均摊就是 $O(n+q\log q)$。

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define int long long
using namespace std;

const int N=3000010,Q=300010;
struct node{
	int x,id;
}q[Q];
int x[N];
bool cmp(node a,node b){
	return a.x<b.x;
}
set<pii>st;
int pw[Q],ed[Q];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	int n,m;
	cin>>n>>m;
	x[0]=-1e18;
	for(int i=1;i<=n;i++)cin>>x[i];
	for(int i=1;i<=m;i++){
		cin>>q[i].x;
		q[i].id=i;
	}
	sort(q+1,q+m+1,cmp);
	int j=m;
	int mul=1,add=0;
	for(int i=n;i>=1;i--){
		while(q[j].x>x[i]&&j>=1){
			pw[q[j].id]=i;
			st.insert({(q[j].x-add)*mul,q[j].id});
			j--;
		}
		add*=-1;
		mul*=-1;
		add+=2*x[i];
		if(mul==1){
			vector<pii>v;
			for(auto it=st.begin();it!=st.end();it++){
				int t=(*it).first;
				if(t*mul+add>x[i-1])break;
				ed[(*it).second]=i;
				v.push_back(*it);
			}
			for(auto qw:v)st.erase(qw);
		}else{
			vector<pii>v;
			for(auto it=st.rbegin();it!=st.rend();it++){
				int t=(*it).first;
				if(t*mul+add>x[i-1])break;
				ed[(*it).second]=i;
				v.push_back(*it);
			}
			for(auto qw:v)st.erase(qw);
		}	
	}
	for(int i=1;i<=m;i++)cout<<pw[i]-ed[i]<<'\n';
	return 0;
}
```
