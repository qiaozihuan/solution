1.9 小时通关金组，你值得拥有！

尝试找出偏序关系。

考虑一个三元组 $(l,r,k)$，区间 $[L,R]$ 对它产生贡献的条件为 $k\le\min\{r,R\}-\max\{l,L\}$，可以拆成以下四种条件：

1. $k\le r-l$（题面给定）；
2. $k\le r-L$，改写成 $L\le r-k$；
3. $k\le R-l$，改写成 $l+k\le R$;
4. $k\le R-L$。

发现这是一个【模板】三维偏序（陌上花开），使用你喜欢的方式维护即可。

我的做法是先按条件 $4$ 排序，然后归并时保证条件 $3$ 的顺序，再将序列提出来分治，归并时保证条件 $2$ 的顺序，同时计算答案，时间复杂度 $O(n\log^2n)$，空间 $O(n)$：
```cpp
#define cmpvv [&](int x,int y){return vv[x]==vv[y]?x<y:vv[x]<vv[y];}
#define cmpv2 [&](int x,int y){return v2[x]==v2[y]?x>y:v2[x]<v2[y];}
int n,K,vv[N],v2[N],p[N];
struct dat{
    int l,r,k;
    void rd(){cin>>l>>r>>k;}
}d[N];
int b1[N],t1,b2[N],t2,b3[N],t3,ans[N];
void cdq3(int l,int r){
    if(l>=r)return;
    int md=l+r>>1,i,p,K;
    cdq3(l,md),cdq3(md+1,r);
    for(i=l,p=md+1,K=0;i<=md;++i){
        while(p<=r&&v2[b3[p]]<=v2[b3[i]])K+=b3[p++]>n;
        if(b3[i]<=n)ans[b3[i]]+=K;
    }
    inplace_merge(b3+l,b3+md+1,b3+r+1,cmpv2);
}
void cdq(int l,int r){
    if(l>=r)return;
    int md=l+r>>1,i;
    cdq(l,md),cdq(md+1,r);
    t1=t2=0;
    for(i=l;i<=md;++i)
        if(p[i]<=n)b1[++t1]=p[i];
    for(i=md+1;i<=r;++i)
        if(p[i]>n)b2[++t2]=p[i];
    if(t1&&t2){
        t3=t1+t2;
        merge(b1+1,b1+t1+1,b2+1,b2+t2+1,b3+1,cmpvv);
        cdq3(1,t3);
    }
    inplace_merge(p+l,p+md+1,p+r+1,cmpvv);
}
int main(){
    ios::sync_with_stdio(false),cin.tie(0);
    int i,j,k,l,r,x,y,z;
    cin>>n;
    for(x=1;x<=n;++x)d[x].rd();
    for(x=1;x<=n;++x)vv[x]=d[x].k,vv[x+n]=d[x].r-d[x].l;
    for(x=1;x<=n+n;++x)p[x]=x;
    sort(p+1,p+n+n+1,cmpvv);
    for(x=1;x<=n;++x){
        vv[x]=d[x].l+d[x].k,vv[x+n]=d[x].r;
        v2[x]=d[x].r-d[x].k,v2[x+n]=d[x].l;
    }
    cdq(1,n+n);
    for(x=1;x<=n;++x)printf("%d\n",ans[x]-1);
    return 0;
}
```
