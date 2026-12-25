这道题是强制在线。

---

暴力 $O(qn^3)$ 直接求函数 $F$ 和函数 $G$ 的值并求和即可。

---

观察函数 $F(i,j)$ 为区间 $[i,j]$ 内不同数的个数，$F(i,j)$ 与 $F(i,j+1)$ 只相差了一个数 $s_{j+1}$，分类讨论：若 $s_{j+1}$ 在区间 $[i,j]$ 中出现过，
则 $F(i,j+1) = F(i,j)$；否则 $F(i,j+1) = F(i,j) +1$。函数 $G$ 是给定集合中不同元素的个数，对于集合 $\{F(i,j)|c \le j \le d\}$，因为 $F(i,j)$ 相邻两项至多差 $1$ 且单调递增，故函数 $G_i = F(i,d) - F(i,c) + 1$。得到一个 $O(qn^2)$ 的暴力。

---

$F(i,j)$ 的值可以 $O(\log n)$ 求解，可以先完成[**P1972 HH的项链**](https://www.luogu.com.cn/problem/P1972)再来看本题（一定要写在线做法），这里提供两种主席树写法（**注意先离散化**）：

1. 记录 $s_i$ 下一次出现的位置为 $nxt[i]$，并将 $nxt[i]$ 单点加一；若 $s_i$ 在之后不出现则不做处理。查询区间 $[l,r]$ 时 $F(l,r) = r-l+1-query(rt[r],1,r)$，$query(l,r)$ 指的是主席树以 $rt[r]$ 为根 $[l,r]$ 的区间和。原理比较显然，若  $s_i$ 在区间 $[l,r]$ 出现了 $cnt$ 次，那么主席树上必然单点加一了 $cnt-1$ 次。
2. 记录 $s_i$ 前一次出现的位置 $pre[i]$ ，并将 $pre[i]$ 单点加一；若未出现则不做处理。$F(l,r) = r-l+1-query(rt[r],r,n)$。这个方法求的是后缀，前一个方法求的是前缀。

这样就得到了一个 $O(qn\log n)$ 的算法。

---

再次观察函数 $G$ ，$G_{i+1}-G_i=F(i+1,d)-F(i+1,c)-F(i,d)+F(i,c)$。分类讨论：若 $s_i$ 在区间 $[i+1,c]$ 中出现，则 $G_{i+1}=G_i$；若在区间 $[i+1,d]$ 中出现，则 $G_{i+1}=G_i+1$；若在区间 $[i+1,d]$ 中未出现，则 $G_{i+1}=G_i$。函数 $G$ 至多差 $1$ 且单调递增，故可以通过二分端点确定区间 $[a,b]$ 中 $e \le G \le f$ 的区间。得到一个 $O(q\log^2 n)$ 的算法（这里的主席树建议写第一种，加一些小剪枝跑的比较快）。

主要代码：
```cpp
int query(int p,int s,int t,int l,int r){
	if(l<=s&&t<=r||!tr[p]) return tr[p];//若这段区间无贡献就提前结束
	int mid=s+t>>1,ans=0;
	if(l<=mid) ans+=query(lc[p],s,mid,l,r);
	if(r>mid) ans+=query(rc[p],mid+1,t,l,r);
	return ans;
}
/*
主函数中可以判断两端的G函数是否会有函数值在[e,f]的区间
if(G(a)>f||G(b)<e){
  lst=0,cout<<"0\n";
  continue;
}
*/
```

---

观察式子 $a \le i \le b\,,\,G_i=F(i,d)-F(i,c)+1=d-c+1-query(rt[d],i,n)+query(rt[c],i,n)$（后缀写法），先将 $e,f$ 减去 $d-c+1$，然后显然可以直接在线段树上二分（只涉及两棵线段树）注意边界和一些细节就行了。我不会前缀写法的线段树二分，具体可见[**这篇题解**](https://www.luogu.com.cn/article/wsly40is)用的就是前缀写法并对它二分。复杂度 $O(q\log n)$。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
inline void read(int &x){
	x=0; int f=1; char ch=getchar();
	while(!isdigit(ch)){
		if(ch=='-') f=-f;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=x*10-48+ch;
		ch=getchar();
	}
	x*=f;
}
const int N=3e5+5,M=6300000;
int n,Q,s[N],mp[N],ys[N],len,lst,e,f,px[4],nxt[N],rt[M],tr[M],lc[M],rc[M],cnt;
void add(int &p,int s,int t,int x,int v){
	if(!p) p=++cnt;
	if(s==t){
		tr[p]=tr[v]+1;
		return;
	}
	int mid=s+t>>1;
	if(x<=mid){
		add(lc[p],s,mid,x,lc[v]);
		rc[p]=rc[v];
	}
	else{
		add(rc[p],mid+1,t,x,rc[v]);
		lc[p]=lc[v];
	}
	tr[p]=tr[lc[p]]+tr[rc[p]];
}
int query(int p,int s,int t,int l,int r){
	if(l<=s&&t<=r||!tr[p]) return tr[p];
	int mid=s+t>>1,ans=0;
	if(l<=mid) ans+=query(lc[p],s,mid,l,r);
	if(r>mid) ans+=query(rc[p],mid+1,t,l,r);
	return ans;
}
int query1(int p,int s,int t,int v,int val){
	if(s==t) return (val+tr[p]-tr[v]>=e?s:n+1);
	int mid=s+t>>1,res=val+tr[rc[p]]-tr[rc[v]],ans=mid+1;
	if(res>=e) ans=min(ans,query1(lc[p],s,mid,lc[v],res));
	else ans=query1(rc[p],mid+1,t,rc[v],val);
	return ans;
}
int query2(int p,int s,int t,int v,int val){
	if(s==t) return (val+tr[p]-tr[v]<=f?s:0);
	int mid=s+t>>1,res=val+tr[rc[p]]-tr[rc[v]],ans;
	if(res>f) ans=query2(lc[p],s,mid,lc[v],res);
	else ans=query2(rc[p],mid+1,t,rc[v],val);
	return ans;
}
inline int ask(int c,int d,int i){
	return query(rt[c],1,n,i,c)-query(rt[d],1,n,i,d);
}
int main(){
	freopen("data.in","r",stdin);
	freopen("data.out","w",stdout);
	read(n),read(Q);
	for(int i=1;i<=n;i++) read(s[i]),ys[i]=s[i];
	sort(ys+1,ys+n+1);
	len=unique(ys+1,ys+n+1)-ys-1;
	for(int i=1;i<=n;i++){
		s[i]=lower_bound(ys+1,ys+len+1,s[i])-ys;
		if(mp[s[i]]) add(rt[i],1,n,mp[s[i]],rt[i-1]);
		else rt[i]=rt[i-1];
		mp[s[i]]=i;
	}
	while(Q--){
		int a,b,c,d,l,r;
		for(int i=0;i<4;i++) read(px[i]),px[i]=(px[i]+lst)%n+1;
		read(e),read(f);
		sort(px,px+4);
		a=px[0],b=px[1],c=px[2],d=px[3];
		int t1=ask(c,d,a),t2=ask(c,d,b);
		e-=d-c+1,f-=d-c+1;
        if(t1>f||t2<e){
            lst=0,cout<<"0\n";
            continue;
        }
		if(t1>=e) l=a;
		else l=query1(rt[c],1,n,rt[d],0);
		if(t2<=f) r=b;
		else r=query2(rt[c],1,n,rt[d],0);
		lst=r-l+1;
		cout<<lst<<'\n';
	}
	return 0;
}
```
