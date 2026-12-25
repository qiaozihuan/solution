考虑用 SA 维护，答案是 $\sum_{i=1}^n\sum_{j=i+height_{rank_i}}^n\max_{i\le k\le j}a_k$，从右往左扫一遍单调栈计算答案。

实现时由于 $height_{rank_i}$ 变化总和最多只有 $O(n)$，直接每次按上一个位置的答案转移这部分就可以做到 $O(n)$ 了，如果使用线性 SA 则总复杂度就可以做到 $O(\sum n)$，代码中还是倍增法。

注意一下值域是 $10^6$，需要离散化之后再跑 SA。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
template<int N>struct SA{
	private:int c[N+5],n,m=N;
	public :int height[N+5];
	public :int rk[N+5];
	public :int sa[N+5];
	private:int s[N+5];
	private:int xx[N+5],yy[N+5];
	private:int*x=xx,*y=yy;
	public :inline void resize(int w){n=w;}
	public :inline void push_back(int w){s[++n]=w;}
	public :inline void pop_back(){--n;}
	public :inline int&operator[](int pos){return s[pos];}
	public :inline void clear(){
		for(int i=1;i<=n;++i)rk[i]=sa[i]=height[i]=x[i]=y[i]=0;m=n=0;
	}
	public :inline void build_SA(){
		memset(c,0,sizeof(int)*(n+1));m=n;
		for(int i=1;i<=n;++i)x[i]=s[i];
		for(int i=1;i<=n;++i)++c[x[i]];
		for(int i=2;i<=m;++i)c[i]+=c[i-1];
		for(int i=n;i>=1;--i)sa[c[x[i]]--]=i;
		for(int k=1;k<=n;k=k<<1){
			int num=0;
			for(int i=n-k+1;i<=n;++i)y[++num]=i;
			for(int i=1;i<=n;i++)if(sa[i]>k)y[++num]=sa[i]-k;
			for(int i=0;i<=m;i++)c[i]=0;
			for(int i=1;i<=n;i++)++c[x[i]];
			for(int i=1;i<=m;i++)c[i]+=c[i-1];
			for(int i=n;i>=1;i--){sa[c[x[y[i]]]--]=y[i];y[i]=0;}
			swap(x,y);num=1;x[sa[1]]=1;
			for(int i=2;i<=n;i++){
				if(y[sa[i]]==y[sa[i-1]]&&y[sa[i]+k]==y[sa[i-1]+k])x[sa[i]]=num;
				else x[sa[i]]=++num;
			}if(num==n)break;
			m=num;
		}
	}
	public :void build_LCP(){
		for(int i=1;i<=n;i++)rk[sa[i]]=i;
		for(int i=1,k=0;i<=n;i++){ 
        	if(rk[i]==1)continue;
			if(k)k--;
			int j=sa[rk[i]-1];
			while(i+k<=n&&j+k<=n&&s[i+k]==s[j+k])k++;
			height[rk[i]]=k;
		}
	}
};
#define ll long long
constexpr int N=1.1e6+5;
int st[N],top,n,a[N];ll calc[N];
SA<N>t;
unordered_map<int,int>ma;int mid;
inline void solve(){
	cin>>n;mid=0,ma.clear();t.clear();t.resize(n);
	for(int i=1;i<=n;++i)cin>>a[i],t[i]=ma[a[i]]?(ma[a[i]]):(ma[a[i]]=++mid);
	t.build_SA(),t.build_LCP();
	long long ans=0;st[top=0]=n+1;
	for(int i=n,now=1;i>=1;--i){
		while(top&&a[st[top]]<a[i])--top;
		st[++top]=i,calc[top]=calc[top-1]+(st[top-1]-i)*(ll)a[i];
		now=min(now,top);int j=i+t.height[t.rk[i]];
		while(now>=1&&st[now-1]<=j)--now;
		while(st[now]>j)++now;
		ans+=calc[now]-(j-st[now])*(ll)a[st[now]];
	}cout<<ans<<'\n';
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	int T;cin>>T;while(T--)solve();
	return 0;
}
```
