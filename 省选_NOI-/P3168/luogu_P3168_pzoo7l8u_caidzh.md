~~怎么没人写树套树啊，写起来很清真啊，稍微卡卡常数就过了qwq~~

这里是树状数组套动态开点线段树的做法，时间复杂度$O(nlog^2n)$，需要一点点卡常

首先看到这道题，对于这种毒瘤的区间修改，我们常见的技巧是进行差分，也就是说，对于区间$[l,r]$，我们给这个区间增加一个数$k$，经过差分后结果就是在$l$添加上$k$，在$r+1$删去$k$

对于权值线段树比较熟悉的同学这时候就可以发现，区间的信息就可以使用权值线段树维护了

考虑怎么进行查询，单点$l$的信息到底存储在哪里，做过树状数组$2$的同学又可以知道，它是所有$[1,l]$的权值线段树的合并，对于这个操作，我们可以考虑使用树状数组套动态开点权值线段树维护这个操作

代码压行严重：
```
#include<bits/stdc++.h>
#define int long long
using namespace std;
int inline read(){
    int num=0,neg=1;char c=getchar();
    while(!isdigit(c)){if(c=='-')neg=-1;c=getchar();}
    while(isdigit(c)){num=(num<<3)+(num<<1)+c-'0';c=getchar();}
    return num*neg;
}
const int maxn=300010;int m,n,tmp[maxn],cnt,ans=1;
int rt[maxn*80],ls[maxn*80],rs[maxn*80],sum[maxn*80],total[maxn*80],tot;
struct Up{int l,r,w;}Up[maxn];//外层树状数组维护时间，内层动态开点值域线段树 
void Pre(){sort(tmp+1,tmp+m+1);cnt=unique(tmp+1,tmp+m+1)-tmp-1;}
void update(int &x,int l,int r,int pos,int val){
	if(!x)x=++tot;int mid=l+r>>1;sum[x]+=tmp[pos]*val;total[x]+=val;if(l==r)return;
	if(mid>=pos)update(ls[x],l,mid,pos,val);if(mid<pos)update(rs[x],mid+1,r,pos,val);
}void Upd(int x,int w,int val){for(int i=x;i<=n;i+=i&(-i))update(rt[i],1,cnt,w,val);}int A[30],lena;
void Query(int l,int r,int k){
	if(l==r){int p=0;for(int i=1;i<=lena;i++)p+=total[A[i]];ans+=tmp[l]*min(p,k);return;}
	int p=0,mid=l+r>>1;for(int i=1;i<=lena;i++)p+=total[ls[A[i]]];
	if(p>=k){for(int i=1;i<=lena;i++)A[i]=ls[A[i]];Query(l,mid,k);}
	else{for(int i=1;i<=lena;i++)ans+=sum[ls[A[i]]],A[i]=rs[A[i]];Query(mid+1,r,k-p);}
}void Q(int pos,int k){lena=0;for(int i=pos;i;i-=i&(-i))A[++lena]=rt[i];Query(1,cnt,k);printf("%d\n",ans);}
signed main()
{
	m=read();n=read();for(int i=1;i<=m;i++){Up[i].l=read();Up[i].r=read();tmp[i]=Up[i].w=read();}
	Pre();for(int i=1;i<=m;i++)Up[i].w=lower_bound(tmp+1,tmp+cnt+1,Up[i].w)-tmp;
	for(int i=1;i<=m;i++)Upd(Up[i].l,Up[i].w,1),Upd(Up[i].r+1,Up[i].w,-1);
	for(int i=1;i<=n;i++){int pos=read(),a=read(),b=read(),c=read();int k=1+(a*ans+b)%c;ans=0;Q(pos,k);}return 0;
}
```
