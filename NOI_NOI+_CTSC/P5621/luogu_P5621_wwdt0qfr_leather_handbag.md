## 思路

显然是一道四维偏序的 DP，DP 转移式为：
$$dp_i=\max_{j=1}^{n}[a_i>a_j,b_i>b_j,c_i>c_j,d_i>d_j]dp_j+w_i$$

发现数据范围 $5\times 10^4$，并不是很大，所以可通过一些神秘优化暴力 $O(n^2)$ 过。

然后正解，显然可以考虑 cdq 分治，它在处理三维偏序的时候是排序去掉一维，分治维护一维，树状数组再维护一维，而排序和树状数组都不能重复使用了，所以可以考虑再套一层 cdq 分治，维护 cdq 分治套 cdq 分治，排序去掉一维，第一层分治去掉第二维，第二层分治去掉第三维，树状数组维护最后一维。

总体和三维偏序差不多，就是多套了一层，具体看代码。

## 代码

```cpp
int n2,n,ans=-INF,m,l[N<<2],f[N],t[N];
struct Node{int s,g,w,d,v,id,f;}a[N],b[N],c[N],c2[N];
bool cmp(Node x,Node y){
    if(x.s^y.s) return x.s<y.s;
    if(x.g^y.g) return x.g<y.g;
    if(x.w^y.w) return x.w<y.w;
    if(x.d^y.d) return x.d<y.d;
    return x.v>y.v;
}
bool cmp2(Node x,Node y){
    if(x.g^y.g) return x.g<y.g;
    if(x.w^y.w) return x.w<y.w;
    if(x.d^y.d) return x.d<y.d;
    return x.s<y.s;
}
bool cmp3(Node x,Node y){
    if(x.w^y.w) return x.w<y.w;
    if(x.d^y.d) return x.d<y.d;
    if(x.s^y.s) return x.s<y.s;
    return x.g<y.g;
}
void clr(int x){for(;x<=m;x+=bit(x))t[x]=-INF;}
void add(int x,int d){for(;x<=m;x+=bit(x))t[x]=max(t[x],d);}
int sum(int x){int res=-INF;for(;x;x-=bit(x))res=max(res,t[x]);return res;}
void init(){
    rep(i,1,n2){
        l[++m]=a[i].s;l[++m]=a[i].g;
        l[++m]=a[i].w;l[++m]=a[i].d;
    }
    sort(l+1,l+m+1);
    m=unique(l+1,l+m+1)-l-1;
    rep(i,1,n2){
        a[i].s=lower_bound(l+1,l+m+1,a[i].s)-l;
        a[i].g=lower_bound(l+1,l+m+1,a[i].g)-l;
        a[i].w=lower_bound(l+1,l+m+1,a[i].w)-l;
        a[i].d=lower_bound(l+1,l+m+1,a[i].d)-l;
    }
}
void cdq2(int l,int r){
    if(l==r) return;
    int mid=(l+r)>>1;
    int L=l,R=mid+1;
    cdq2(l,mid);
    rep(i,l,r) c[i]=c2[i];
    sort(c+L,c+mid+1,cmp3);
    sort(c+R,c+r+1,cmp3);
    while(L<=mid&&R<=r){
        if(c[L].w<=c[R].w){
            if(c[L].f) add(c[L].d,f[c[L].id]);
            L++;
        }else{
            if(!c[R].f) f[c[R].id]=max(f[c[R].id],sum(c[R].d)+c[R].v);
            R++;
        }
    }
    for(;R<=r;R++)if(!c[R].f)f[c[R].id]=max(f[c[R].id],sum(c[R].d)+c[R].v); 
    rep(i,l,L-1)if(c[i].f)clr(c[i].d);
    cdq2(mid+1,r);
}
void cdq(int l,int r){
    if(l==r) return;
    int mid=(l+r)>>1;
    cdq(l,mid);
    rep(i,l,r){
        c2[i]=b[i];
        c2[i].f=(i<=mid);
    }
    sort(c2+l,c2+r+1,cmp2);
    cdq2(l,r);
    cdq(mid+1,r);
}
signed main(){
    read(n2);
    rep(i,1,n2){
        read(a[i].s,a[i].g,a[i].w,a[i].d,a[i].v);
        ans=max(ans,a[i].v);
    }
    init();sort(a+1,a+n2+1,cmp);
    rep(i,1,n2)
        if((a[i].s^b[n].s)||(a[i].g^b[n].g)||(a[i].w^b[n].w)||(a[i].d^b[n].d)) b[++n]=a[i];
        else if(a[i].v>0) b[n].v+=a[i].v;
    rep(i,1,n) f[i]=b[i].v,b[i].id=i;
    rep(i,1,m) t[i]=-INF;
    cdq(1,n);
    rep(i,1,n) ans=max(ans,f[i]);
    put(ans);
    return 0;
}
```
