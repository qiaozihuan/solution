有意思的拆式子题。考虑一条篮球轨迹 $a,v,l$ 在 $t$ 时刻的高度为  
$$-\frac{1}{2} g(t-l)^2+vt+a=-\frac{1}{2}gt^2+gtl-\frac{1}{2}gl^2+vt+a.$$

式子的参数只跟直线有关，整理得：高度  
$$h=(gl+v)t-\frac{1}{2}gl^2+a-\frac{1}{2}gt^2.$$

令 $k=gl+v$，$b=-\frac{1}{2}gl^2+a$，而 $-\frac{1}{2}gt^2$ 只是一个常数，问题就变成给定若干线段求某横坐标下最高点的位置了。用李超线段树解决。

值得注意的是，李超树不能计算实数坐标。题目里所有的小数均为 $3$ 位小数，考虑把 $t$ 放大 $1000$ 倍，同时把所有直线的 $k$ 缩小 $1000$ 倍，就在不影响式子的值的情况下变成可以做的问题了。

我的代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int M=1e5+7,X=1e9;
const long double g=9.8,eps=1e-9,inf=1e18;
int m;
string op;
long double a,v,l,r,x,res;
int get(long double x){//处理 double * int 的精度问题
    x*=1000;
    int v1=floorl(x),v2=ceill(x);
    return x-v1<v2-x?v1:v2;
}
struct LINE{
    long double k,b;
}line[M];
int cnt;
long double f(int num,int x){
    return line[num].k*x+line[num].b;
}
struct segment{
    int lc,rc,num;
}t[M*32];
int head,tot;
bool cmp(long double a,long double b){
    return a-b>eps;
}
void insert(int &id,int ql,int qr,int l,int r,int p){
    if(!id)id=++tot;
    int mid=l+r>>1;
    if(ql<=l&&r<=qr){
        if(cmp(f(p,mid),f(t[id].num,mid)))swap(p,t[id].num);
        if(l==r)return ;
        if(cmp(f(p,l),f(t[id].num,l)))insert(t[id].lc,ql,qr,l,mid,p);
        if(cmp(f(p,r),f(t[id].num,r)))insert(t[id].rc,ql,qr,mid+1,r,p);
        return ;
    }
    if(ql<=mid)insert(t[id].lc,ql,qr,l,mid,p);
    if(qr>mid) insert(t[id].rc,ql,qr,mid+1,r,p);
}
long double max(long double a,long double b){
    return (a-b>eps?a:b);
}
long double query(int id,int p,int l,int r){
    if(l==r)return f(t[id].num,l);
    int mid=l+r>>1;
    long double res=f(t[id].num,p);
    if(p<=mid)res=max(query(t[id].lc,p,l,mid),res);
    else res=max(query(t[id].rc,p,mid+1,r),res);
    return res;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    line[0].b=-inf;
    cin>>m;
    while(m--){
        cin>>op;
        if(op[0]=='q'){
            cin>>x;
            res=query(head,get(x),-X,X)-g*x*x/2;
            (res<=-inf?cout<<"Undefined\n":cout<<setprecision(6)<<fixed<<res<<"\n");
        }
        else{
            cin>>a>>v>>l>>r;
            line[++cnt]=(LINE){(g*l+v)/1000,-g*l*l/2-v*l+a};
            insert(head,get(l),get(r),-X,X,cnt);
        }
    }
    return 0;
}
```
