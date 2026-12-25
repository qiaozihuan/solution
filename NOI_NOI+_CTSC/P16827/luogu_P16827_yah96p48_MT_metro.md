#### 详解

水紫！

先设询问串长度为 $N$。把 $S_i$ 所有前缀和后缀的哈希值存起来，排序去重，用二分判断就可以了。

然后预处理：

- $P[i]$：前缀 $T[1..i]$ 是否合法（$1\le i\le N$）。
- $Q[j]$：后缀 $T[j..N]$ 是否合法（$2\le j\le N$）。
- $r[i]$：从 $i$ 起，跟某个 $S$ 前缀匹配的最远右端点。
- $l[j]$：以 $j$ 结尾，跟某个 $S$ 后缀匹配的最远左端点。

接着，划分 $(i,j)$ 需满足 $1\le i<j\le N-1$，$P[i]=1$，$Q[j]=1$，且 $j\le r[i]$ 或 $i\ge l[j]$。

最后容斥计数就可以了：
1. 固定 $i$（$P[i]=1$），累加 $j\in(i,\min(N-1,r[i])]$ 且 $Q[j]=1$ 的个数，前缀和 $O(1)$，得 $C_1$。
3. 固定 $j$（$Q[j]=1$），累加 $i\in[\max(1,l[j]),j-1]$ 且 $P[i]=1$ 的个数，前缀和 $O(1)$，得 $C_2$。
3. 减去“两端都延伸”的重复：从小到大扫 $i$，把 $l[j]\le i$ 的 $j$ 加入树状数组，查询 $(i,r[i]]$ 内 $j$ 的个数并扣掉，得 $C_3$。

最终答案 $C_1+C_2-C_3$。单次 $O(N\log N)$，总复杂度 $O((\sum|S_i|+\sum|T_i|)\log L)$。肯定可以过。

#### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const ull B=131,C=13331;
const int MX=500005;
ull pw1[MX],pw2[MX],x1[MX],x2[MX],s1[MX],s2[MX],z1[MX],z2[MX];
int np,ns,p[MX],q[MX],R[MX],L[MX],sp[MX],ss[MX],bt[MX],h[MX],nx[MX],v[MX];
pair<ull,ull> t[MX];
void ini(){
	pw1[0]=pw2[0]=1;
	for(int i=1;i<MX;++i){
		pw1[i]=pw1[i-1]*B;
		pw2[i]=pw2[i-1]*C;
	}
}
void ad(const string& s){
	int l=s.size();
	z1[0]=z2[0]=0;
	for(int i=0;i<l;++i){
		z1[i+1]=z1[i]*B+(unsigned char)s[i];
		z2[i+1]=z2[i]*C+(unsigned char)s[i];
		x1[np]=z1[i+1];x2[np]=z2[i+1];++np;
	}
	for(int i=0;i<l;++i){
		s1[ns]=z1[l]-z1[i]*pw1[l-i];
		s2[ns]=z2[l]-z2[i]*pw2[l-i];
		++ns;
	}
}
bool pf(ull u1,ull u2){
	int l=0,r=np-1;
	while(l<=r){
		int m=(l+r)>>1;
		if(x1[m]==u1&&x2[m]==u2) return 1;
		if(x1[m]!=u1){
			if(u1<x1[m]) r=m-1;
			else l=m+1;
		}else{
			if(u2<x2[m]) r=m-1;
			else l=m+1;
		}
	}
	return 0;
}
bool sf(ull u1,ull u2){
	int l=0,r=ns-1;
	while(l<=r){
		int m=(l+r)>>1;
		if(s1[m]==u1&&s2[m]==u2) return 1;
		if(s1[m]!=u1){
			if(u1<s1[m]) r=m-1;
			else l=m+1;
		}else{
			if(u2<s2[m]) r=m-1;
			else l=m+1;
		}
	}
	return 0;
}
bool ck(ull u1,ull u2){return pf(u1,u2)||sf(u1,u2);}
long long go(const string& T){
	int N=T.size();
	for(int i=0;i<N;++i){
		z1[i+1]=z1[i]*B+(unsigned char)T[i];
		z2[i+1]=z2[i]*C+(unsigned char)T[i];
	}
	for(int i=1;i<=N;++i) p[i]=ck(z1[i],z2[i]);
	for(int j=1;j<=N-1;++j){
		ull u1=z1[N]-z1[j]*pw1[N-j],u2=z2[N]-z2[j]*pw2[N-j];
		q[j]=ck(u1,u2);
	}
	for(int i=0;i<N;++i){
		int lo=1,hi=N-i,a=0;
		while(lo<=hi){
			int mid=(lo+hi)>>1;
			ull u1=z1[i+mid]-z1[i]*pw1[mid],u2=z2[i+mid]-z2[i]*pw2[mid];
			if(pf(u1,u2)){a=mid;lo=mid+1;}
			else hi=mid-1;
		}
		R[i]=i+a;
	}
	for(int j=1;j<=N;++j){
		int lo=1,hi=j,a=0;
		while(lo<=hi){
			int mid=(lo+hi)>>1,l=j-mid;
			ull u1=z1[j]-z1[l]*pw1[mid],u2=z2[j]-z2[l]*pw2[mid];
			if(sf(u1,u2)){a=mid;lo=mid+1;}
			else hi=mid-1;
		}
		L[j]=j-a;
	}
	for(int i=1;i<=N;++i) sp[i]=sp[i-1]+p[i];
	for(int i=1;i<=N;++i) ss[i]=ss[i-1]+q[i];
	long long c1=0,c2=0,c3=0;
	for(int i=1;i<=N-2;++i) if(p[i]){
		int r=min(N-1,R[i]);
		if(r>i) c1+=ss[r]-ss[i];
	}
	for(int j=2;j<=N-1;++j) if(q[j]){
		int l=max(1,L[j]);
		if(l<=j-1) c2+=sp[j-1]-sp[l-1];
	}
	memset(h,0,(N+1)*sizeof(int));
	memset(bt,0,(N+2)*sizeof(int));
	int tot=0;
	for(int j=2;j<=N-1;++j) if(q[j]){
		int l=L[j];
		if(l<2){
			for(int p=j;p<=N;p+=p&-p) ++bt[p];
		}else{
			v[++tot]=j;nx[tot]=h[l];h[l]=tot;
		}
	}
	for(int i=1;i<=N-2;++i){
		if(i>=2){
			for(int e=h[i];e;e=nx[e]){
				int x=v[e];
				for(int p=x;p<=N;p+=p&-p) ++bt[p];
			}
		}
		if(p[i]){
			int r=min(N-1,R[i]);
			if(r>i){
				int sr=0,sl=0;
				for(int p=r;p;p-=p&-p) sr+=bt[p];
				for(int p=i;p;p-=p&-p) sl+=bt[p];
				c3+=sr-sl;
			}
		}
	}
	return c1+c2-c3;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	ini();
	int n,m;cin>>n>>m;
	string s;
	while(n--){cin>>s;ad(s);}
	for(int i=0;i<np;++i) t[i]=make_pair(x1[i],x2[i]);
	sort(t,t+np);
	np=unique(t,t+np)-t;
	for(int i=0;i<np;++i) x1[i]=t[i].first,x2[i]=t[i].second;
	for(int i=0;i<ns;++i) t[i]=make_pair(s1[i],s2[i]);
	sort(t,t+ns);
	ns=unique(t,t+ns)-t;
	for(int i=0;i<ns;++i) s1[i]=t[i].first,s2[i]=t[i].second;
	while(m--){cin>>s;cout<<go(s)<<endl;}
	return 0;
}
```
