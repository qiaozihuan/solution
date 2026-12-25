## 思路
看了一圈并没有什么思路，发现部分分给得很足，有整整 $70pts$，不妨我们先从部分分入手。

因为我们要把整个块都染成 `+`，所以我们可以贪心地进行染色。具体地，只要有一个 `+` 片段能将旁边的 `-` 片段感染，那我们一定选择在此刻进行染色。那怎么乱搞都可，这里选择的是用栈维护，时间复杂度 $O(n)$。

将上面的代码 copy 一份保存，我们考虑如何把它扩展到一般情况。发现我们可以把每个片段拆开进行如上操作，这在大体上是十分相似的。唯一需要增加考虑的是边界位置该如何处理。手构几组场景发现，对于一个**左**边界 $i$ 而言，如果 $S_i=S_{i-1}$ 或 $S_i=T_{i-1}$ 且 $i\ne 1$ 就是错误的。于是我们在进行上述判断后再来一个简单特判即可。

### 代码
写得挺屎，将就看吧。
```cpp
#include<stack>
#include<iostream>
#define int long long
using namespace std;
int t;
stack<pair<int,int> > stk;
string S1,S2;
void Push(int st,int sum,int an){
	if(st==!an&&!stk.empty()){
		auto a=stk.top();
		int id=a.first,val=a.second;
		if(val>sum||st==id) st=id,sum+=val,stk.pop();
	}
	if(st==an)
		while(!stk.empty()){
			auto a=stk.top();
			int id=a.first,val=a.second;
			if(id==st||sum>val) sum+=val,stk.pop();
			else break;
		}
	if(st!=-1) stk.push({st,sum});
}
bool work(string s1,string s2,int an){
	int n=s1.size();s1='6'+s1,s2='6'+s2;
	while(!stk.empty()) stk.pop();
	int st=-1,sum=0;
	for(int i=1;i<=n;i++){
		int x=(s1[i]=='+'?1:0);
		if(x!=st) Push(st,sum,an),sum=0;
		sum++,st=x;
	}
	Push(st,sum,an);
	if(stk.size()==1&&stk.top().first==an) return 1;
	return 0;
}
void solve(){
	cin>>S1>>S2;int n=S1.size();S1='6'+S1,S2='6'+S2;
	string s1,s2;int st=-1;
	for(int i=1;i<=n;i++){
		int x=(S2[i]=='+'?1:0);
		if(x!=st){
			if(st!=-1&&!work(s1,s2,st)) return void(cout<<"No\n");
			if(st!=-1&&(S1[i]==(st==1?'+':'-')||S1[i]==S1[i-1])) return void(cout<<"No\n");
			s1.clear();s2.clear();
		}
		s1+=S1[i],s2+=S2[i];st=x;
	}
	if(!work(s1,s2,st)) cout<<"No\n";
	else cout<<"Yes\n";
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>t;while(t--) solve();
	return 0;
}
```
