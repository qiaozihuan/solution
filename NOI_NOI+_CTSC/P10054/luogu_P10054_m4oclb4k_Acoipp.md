## 分析

首先考虑双指针，设能够通过第一种方法到达的点对有 $A$ 个，能够通过第二种方法到达的点对有 $B$ 个，两种方法都可以互相到达的点对有 $C$ 个，那么实际上有效点对只有 $A+B-C$ 个。

$A$ 和 $B$ 是比较好计算的，在双指针（一个并查集撤销一个并查集合并）的时候就可以通过组合数 $C_n^2$ 得出，考虑如何计算 $C$。

设 $T_{i,j}$ 表示在 $i$ 号第一种连通块，$j$ 号第二种连通块的点有多少个，那么 $C=\sum C_{T_{i,j}}^2$。每次合并两个连通块的时候，启发式合并 $T_{k_1}$ 和 $T_{k_2}$ 即可；分裂两个连通块的时候可以直接暴力枚举较小的那个连通块修改对应的 $T_{i,j}$ 的值即可动态维护出 $C$。

$T$ 用 `map` 存储即可，时间复杂度为 $O(n \log^2 n)$，但是跑得很快，每个点大概只有 300ms 左右。

## 代码

代码如下，仅供参考：

```cpp
#include<bits/stdc++.h>
#define calc(opp) ((opp)*((opp)-1)/2)
#define ll long long
#define N 200005 
using namespace std;
inline char nc(){
	static char buf[1000000],*p=buf,*q=buf;
	return p==q&&(q=(p=buf)+fread(buf,1,1000000,stdin),p==q)?EOF:*p++;
}
inline ll read(){
	ll res = 0;
	char c = nc();
	while(c<'0'||c>'9')c=nc();
	while(c<='9'&&c>='0')res=res*10+c-'0',c=nc();
	return res;
}
char obuf[1<<21],*p33=obuf; 
inline void pc(char c){ 
	p33-obuf<=(1<<20)?(*p33++=c):(fwrite(obuf,p33-obuf,1,stdout),p33=obuf,*p33++=c); 
} 
inline void write(ll x){ 
	if(x<0) pc('-'),x=-x; 
	if(x>9) write(x/10); 
	pc(x%10+'0'); 
}
ll n,a,b,k,i,j,type[N],now1,now2,now3,ans=LLONG_MAX,ini[N];
struct dsu2{
	ll fath[N],si[N];
	map<ll,ll> cnt[N];
	inline void init(ll x){
		for(ll i=1;i<=x;i++) fath[i]=i,si[i]=1,now2+=calc(1),cnt[i][ini[i]]=1,now3+=calc(1);
	}
	inline ll gf(ll x){return x==fath[x]?x:gf(fath[x]);}
	inline ll merge(ll x,ll y){
		ll s1 = gf(x),s2 = gf(y);
		if(s1==s2) return 0;
		if(si[s1]>si[s2]) s1^=s2^=s1^=s2;
		now2-=calc(si[s1]),now2-=calc(si[s2]),now2+=calc(si[s1]+si[s2]);
		for(auto pos=cnt[s1].begin();pos!=cnt[s1].end();pos++){
			now3-=calc(pos->second),now3-=calc(cnt[s2][pos->first]);
			cnt[s2][pos->first] += pos->second;
			now3+=calc(cnt[s2][pos->first]);
		}
		fath[s1] = s2,si[s2] += si[s1];
		return 1;
	}
}s2;
struct dsu1{
	ll fath[N],si[N],top,sta1[N],sta2[N];
	vector<ll> op[N],sta3[N];
	inline void init(ll x){
		for(ll i=1;i<=x;i++) fath[i]=i,si[i]=1,now1+=calc(1),op[i].push_back(i);
	}
	inline ll gf(ll x){return x==fath[x]?x:gf(fath[x]);}
	inline ll merge(ll x,ll y){
		ll s1 = gf(x),s2 = gf(y);
		if(s1==s2) return 0;
		if(si[s1]>si[s2]) s1^=s2^=s1^=s2;
		now1-=calc(si[s1]),now1-=calc(si[s2]),now1+=calc(si[s1]+si[s2]);
//		cout<<"! "<<si[s1]<<" "<<si[s2]<<" "<<si[s1]+si[s2]<<" "<<calc(si[s1])<<" "<<calc(si[s2])<<" "<<calc(si[s1]+si[s2])<<endl;
		for(ll i=0;i<op[s1].size();i++) op[s2].push_back(op[s1][i]);
		fath[s1] = s2,si[s2] += si[s1];
		top++,sta1[top] = s1,sta2[top] = s2,sta3[top] = op[s1];
		return 1;
	}
	inline void pop_back(){
		for(ll i=0;i<sta3[top].size();i++){
			now3 -= calc(s2.cnt[s2.gf(sta3[top][i])][sta2[top]]);
			s2.cnt[s2.gf(sta3[top][i])][sta2[top]]--;
			now3 += calc(s2.cnt[s2.gf(sta3[top][i])][sta2[top]]);
			now3 -= calc(s2.cnt[s2.gf(sta3[top][i])][sta1[top]]);
			s2.cnt[s2.gf(sta3[top][i])][sta1[top]]++;
			now3 += calc(s2.cnt[s2.gf(sta3[top][i])][sta1[top]]);
		}
		now1-=calc(si[sta2[top]]),now1+=calc(si[sta1[top]]),now1+=calc(si[sta2[top]]-si[sta1[top]]);
		fath[sta1[top]] = sta1[top],fath[sta2[top]] = sta2[top],si[sta2[top]] -= si[sta1[top]];
		top--;
	}
};
dsu1 s1;
struct node{ll x,y,z;}p1[N],p2[N];
inline bool cmp(node a,node b){return a.z<b.z;}
int main(){
	n=read(),a=read(),b=read(),k=read();
	for(i=1;i<=a;i++) p1[i].x=read(),p1[i].y=read(),p1[i].z=read();
	sort(p1+1,p1+a+1,cmp);
	for(i=1;i<=b;i++) p2[i].x=read(),p2[i].y=read(),p2[i].z=read();
	sort(p2+1,p2+b+1,cmp);
	s1.init(n);
	for(i=1;i<=a;i++) type[i] = s1.merge(p1[i].x,p1[i].y);
	for(i=1;i<=n;i++) ini[i] = s1.gf(i);
	s2.init(n);
	for(i=a,j=0;i>=0;i--){
		while(j<b&&now1+now2-now3<k){
			j++;
			s2.merge(p2[j].x,p2[j].y);
		}
//		cout<<i<<" "<<j<<" "<<now1<<" "<<now2<<" "<<now3<<endl;
		if(now1+now2-now3>=k) ans=min(ans,p1[i].z+p2[j].z);
		if(type[i]) s1.pop_back();
	}
	if(ans!=LLONG_MAX) write(ans);
	else pc('-'),pc('1');
	return fwrite(obuf,p33-obuf,1,stdout),0;
}
```
