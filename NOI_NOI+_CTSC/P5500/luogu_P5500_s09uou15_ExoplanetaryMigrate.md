挺简单的一道。

首先考虑刻画这个女装。将前一半和后一半交换，放到环上看相当于旋转了一段距离，多次女装的效果都可以只用一次完成。所以我们只需要考虑不女装和一次女装（前面和后面拼接）的情况。

考虑用线段树维护。类似于最大子段和的思路，维护：左端点颜色、右端点颜色、左颜色段长度、右颜色段长度、区间最长颜色段、区间是否同色或区间颜色。

合并也是简单的，照着最大子段和的思路分讨一下就行了。

具体实现见代码。

:::info[代码]
```cpp
#include<bits/stdc++.h>
//#define int long long
#define fr for

using namespace std;
inline int read(){
	int x=0,f=0;char ch=getchar();
	while(ch<'0'||ch>'9'){
		f|=ch=='-';
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return f?-x:x;
}
const int N=200007;
int a[N];
namespace sgt{
  #define info db23gbfd23b8ydw08yvd2w3v0tf0y3e8wgftgywevg
  struct info{
    int lmax,rmax,maxn,lcol,rcol,col;
    info(const int& lm,const int&rm,const int&mx,const int&lc,const int&rc,const int&cc):lmax(lm),rmax(rm),maxn(mx),lcol(lc),rcol(rc),col(cc){}
    info(){
      lmax=rmax=maxn=lcol=rcol=0;
    }
    info operator+(const info&rhs)const{
      info res;
      res.lcol =lcol;
      res.rcol =rhs.rcol;
      if(col==rhs.col&&col!=0)res.col=col;
      else res.col =0;
      if(!col||col!=rhs.lcol){
        res.lmax =lmax;
      }
      else res.lmax=lmax+rhs.lmax;
      if(!rhs.col||rcol!=rhs.col){
        res.rmax=rhs.rmax;
      }
      else res.rmax=rmax+rhs.rmax;
      res.maxn =max({maxn ,rhs.maxn});
      if(rcol==rhs.lcol&&rcol!=0)res.maxn=max(res.maxn,rmax+rhs.lmax);
      return res;
    }
  }tr[N<<2];
  int lz[N<<2];
  #define lc(u) (u<<1)
  #define rc(u) (u<<1|1)
  #define mid ((l+r)>>1)
  void up(int u){
    tr[u]=tr[lc(u)]+tr[rc(u)];
  }
  void down(int u,int l,int r){
    if(lz[u]){
      tr[lc(u)]=info(mid-l+1,mid-l+1,mid-l+1,lz[u],lz[u],lz[u]);
      tr[rc(u)]=info(r-mid,r-mid,r-mid,lz[u],lz[u],lz[u]);
      lz[lc(u)]=lz[u];
      lz[rc(u)]=lz[u];
      lz[u]=0;
    }
  }
  void build(int u,int l,int r){
    if(l==r){
      tr[u]=info(1,1,1,a[l],a[l],a[l]);
      return;
    }
    build(lc(u),l,mid);
    build(rc(u),mid+1,r);
    up(u);
  }
  void upd(int u,int l,int r,int ql,int qr,int k){
    if(ql<=l&&r<=qr){
      tr[u]=info(r-l+1,r-l+1,r-l+1,k,k,k);
      lz[u]=k;return;
    }
    down(u,l,r);
    if(ql<=mid)upd(lc(u),l,mid,ql,qr,k);
    if(qr>mid)upd(rc(u),mid+1,r,ql,qr,k);
    up(u);
  }
  info qry(int u,int l,int r,int ql,int qr){
    if(ql<=l&&r<=qr)return tr[u];
    down(u,l,r);
    if(ql<=mid&&(!(qr>mid)))return qry(lc(u),l,mid,ql,qr);
    else if(qr>mid&&(!(ql<=mid)))return qry(rc(u),mid+1,r,ql,qr);
    else return qry(lc(u),l,mid,ql,qr)+qry(rc(u),mid+1,r,ql,qr);
  }
}
using namespace sgt;
char c[4];
signed main(){
  int n=read(),m=read();
  fr(int i=1;i<=n;i++)a[i]=read();
  build(1,1,n);
  while(m--){
    scanf("%s",c+1);
    int l=read(),r=read(),k=read();
    switch (c[1]){
      case 'R':{
        upd(1,1,n,l,r,k);
        break;
      }
      case 'Q':{
        info res=qry(1,1,n,l,r);
        int ans=res.maxn ;
        if(k>=1&&res.lcol ==res.rcol )ans=max(ans,min(r-l+1,res.lmax +res.rmax ));
        printf("%lld\n",ans);
        break;
      }
    }
  }
	return 0;
}



```

:::
