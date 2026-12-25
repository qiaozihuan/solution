# P16049 [ICPC2022 NAC] Reset 题解

## 题意

有 $n$ 个任务，危机将在第 $c$ 秒到来。

每个任务初始耗时 $t_i$，对任务研究 $1$ 秒，任务完成时间减少 $d_i$，最低降到 $0$。

### 思路

二分答案：二分重置次数 $m$。$\text{check(m)}$ 判断 $m$ 次重置是否可行。

设 $p=\lfloor t/d\rfloor$，$q=t\bmod d$。

- 前 $p-1$ 次研究：每次固定削减 $d$。
- 继续研究，后面最多还有 $2$ 次有意义的操作：一次为 $q$，之后收益为 $0$。

- 所以在预处理时，对每个任务只需要存后面 $2$ 个收益，存入 $g_i$。
- 贪心策略：先拿收益大的研究操作。所以在预处理时按 $d_i$ 从大到小排序，先拿收益高的研究。
```cpp
#include<bits/stdc++.h>
#define i1 __int128
#define int long long
#define pii pair<int,int>
using namespace std;
const int N=2e5+10;
int n,c;
int cc;
int t[N],d[N];
int s[N];
int f[N];
int ff[N];
int id[N];
vector<int> g[N];
bool cmp(int a,int b){
	return d[a]>d[b];
}
void pre(){
	cc=0;
	for(int i=1;i<=n;i++){
		int tt=t[id[i]];
		int dd=d[id[i]];
		int p=tt/dd;
		int q=tt%dd;
		if(q==0){
			s[i]=p;
		}else{
			s[i]=p+1;
		}
		f[i]=max(0ll,p-1);
		ff[i]=max(1ll,tt-dd+1);
		cc+=(i1)ff[i];
		g[i].clear();
		for(int j=f[i];j<s[i];j++){
			i1 fa;
			if((i1)j*dd>=tt){
				fa=0;
			}else{
				fa=max(1ll,tt-dd+1-(int)j*dd);
			}
			i1 fb;
			if((i1)(j+1)*dd>=tt){
				fb=0;
			}else{
				fb=max(1ll,tt-dd+1-(int)(j+1)*dd);
			}
			g[i].push_back((int)(fa-fb));
		}
	}
}
bool check(int m){
    i1 b=(i1)m*(i1)c;
    i1 gain=0;
    vector<int> bu;
    bu.clear();
    bu.reserve(n*2);
    for(int i=1;i<=n;i++){
    	int ca=min(f[i],m);
        int ta=ca;
        gain+=(i1)ta*d[id[i]];
        b-=ta;
        if(ta==ca&&b>0){
        	int l=m-ta;
	        for(int j=0;j<(int)g[i].size()&&l>0&&b>0;j++){
	            bu.push_back(g[i][j]);
	            l--;
	        }
		}
        
    }
    if(b>0&&!bu.empty()){
        sort(bu.begin(),bu.end(),greater<int>());
        int ta=(int)bu.size();
        if((i1)ta>b) ta=(int)b;
        for(int i=0;i<ta;i++) gain+=(i1)bu[i];
    }
    return (cc-gain)<=(i1)c;
}
signed main(){
	cin>>n>>c;
	for(int i=1;i<=n;i++){
		cin>>t[i]>>d[i];
		id[i]=i;
	}
	sort(id+1,id+1+n,cmp);
	pre();
	if(check(0)){
		cout<<0;
		return 0;
	}
	int l=1;
	int r=0;
	int ans=0;
	for(int i=1;i<=n;i++) r+=s[i];
	ans=r;
	while(l<=r){
		int m=(l+r)>>1;
		if(check(m)){
			r=m-1;
			ans=m;
		}else{
			l=m+1;
		}
	}
	cout<<ans;
}
```
