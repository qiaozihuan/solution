### 思路

首先做个前缀和，发现对于区间 $[l,r]$ 答案为 $\min\limits_{i=l}^{r}\left\lfloor{\dfrac{sum[i]-sum[l-1]}{i-l+1}}\right\rfloor$ ，考虑从右往左扫描线，发现待选点构成凸壳，所以直接维护凸壳，查询三分即可，因为还有个 $r$ 的限制，上个树状数组即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,a[200010],ans[200010];vector<array<int,2>>Q[200010];
struct Info{
	vector<int>st;int top=0;
	void push(int x){
		while(top>1&&(a[st[top-1]]-a[x])*(st[top-2]-st[top-1])>(a[st[top-2]]-a[st[top-1]])*(st[top-1]-x)) st.pop_back(),top--;
		st.push_back(x);top++; 
	}
	int query(int x){
		auto f=[&](int y){return 1.*(a[st[y]]-a[x])/(st[y]-x);};auto g=[&](int y){return floor(f(y));};
		if(top==1) return g(0);int l=0,r=top-1,mid;auto check=[&](int y){return f(y)<f(y+1);};
		while(l+1<r) check(mid=l+r>>1)?r=mid:l=mid+1;return min({g(l),g(r)});
	}
}c[200010];
void add(int x,int y){for(;x<=n;x+=x&-x) c[x].push(y);}
int ask(int x,int y){int ans=1e18;for(;x;x-=x&-x) if(c[x].top) ans=min(ans,c[x].query(y));return ans;}
signed main(){
	n=read();m=read();for(int i=1;i<=n;i++) a[i]=a[i-1]+read();for(int i=1;i<=m;i++){int l=read(),r=l+read()-1;Q[l].push_back({r,i});}
	for(int i=n;i;i--){add(i,i);for(auto j:Q[i]) ans[j[1]]=ask(j[0],i-1);}
	for(int i=1;i<=m;i++){if(ans[i]<0) cout<<"stay with parents\n";else cout<<ans[i]<<'\n';}
    return 0;
}
```
