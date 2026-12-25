## 前言

也许拼好题也是好题？

## 题目分析

### 第一题

容易发现 $y$ 相同可以划分成若干段，使得每段中的点都能互相到达。

然后扫描线（双指针），维护 $[y-E,y]$ 的区间 $x$ 最值。我第一反应是开一堆单调队列，每次值发生变化都跑到线段树上修改一次。但是似乎不用这么麻烦因为值除非因为过期不会变小，直接赋值查区间最值的线段树维护就行。

### 第二题

类似的考虑扫描线，但不同于上一题只需要维护一个区间的信息，这个需要维护所有后缀信息。

区间查询你首先需要线段树，你对每个线段树节点维护后缀最大值信息，这个可以用单调栈。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=2e5+1,X=5e4;
int n,h,rt,tot,E,isEsame=1,t_base[N],*t=t_base+(N/2),ans;
array<int,4>a[N];
vector<array<int,3> >xs[N];
struct SgtNode1{
    int l,r,ls,rs,maxv;
    SgtNode1(int l=0,int r=0):l(l),r(r),ls(0),rs(0),maxv(0){}
}tr1[N];
void pushup1(int cur){
    tr1[cur].maxv=max(tr1[tr1[cur].ls].maxv,tr1[tr1[cur].rs].maxv);
    return;
}
void build1(int l,int r,int&cur){
    tr1[cur=(++tot)]=SgtNode1(l,r);
    if(l==r)
        return;
    int mid=midpoint(l,r);
    build1(l,mid,tr1[cur].ls),build1(mid+1,r,tr1[cur].rs);
    return pushup1(cur);
}
void modify1(int pos,int val,int cur){
    if(tr1[cur].l==tr1[cur].r){
        tr1[cur].maxv=val;
        return;
    }
    int mid=midpoint(tr1[cur].l,tr1[cur].r);
    if(pos<=mid)
        modify1(pos,val,tr1[cur].ls);
    else
        modify1(pos,val,tr1[cur].rs);
    return pushup1(cur);
}
int query1(int l,int r,int cur){
    if(l<=tr1[cur].l&&tr1[cur].r<=r)
        return tr1[cur].maxv;
    int mid=midpoint(tr1[cur].l,tr1[cur].r),ret=0;
    if(l<=mid)
        ret=max(ret,query1(l,r,tr1[cur].ls));
    if(mid<r)
        ret=max(ret,query1(l,r,tr1[cur].rs));
    return ret;
}
void calc1(){
    sort(a+1,a+n+1,[](array<int,4>a,array<int,4>b)->bool{
        if(a[1]!=b[1])
            return a[1]<b[1];
        else
            return a[0]<b[0];
    });
    for(int i=1,l=1,s=0;i<=n;i++){
        s+=a[i][3];
        if(i<n&&a[i][1]==a[i+1][1]&&a[i+1][0]-a[i][0]<=E)
            continue;
        xs[a[i][1]].push_back({l,i,s});
        l=i+1,s=0;
    }
    build1(-X,X,rt);
    for(int i=1;i<=h;i++){
        if(i-E-1>=1){
            for(auto[l,r,val]:xs[i-E-1])
                for(int j=l;j<=r;j++)
                    if(t[a[j][0]]==i-E-1)
                        modify1(a[j][0],0,rt);
        }
        for(auto[l,r,val]:xs[i]){
            int xl=a[l][0],xr=a[r][0],nval=val+query1(max(xl-E,-X),min(xr+E,X),rt);
            for(int j=l;j<=r;j++){
                modify1(a[j][0],nval,rt);
                t[a[j][0]]=i;
            }
            ans=max(ans,nval);
        }
    }
    return print("{}",ans);
}
struct SgtNode2{
    int l,r,ls,rs;
    vector<array<int,2> >val;
    SgtNode2(int l=0,int r=0):l(l),r(r),ls(0),rs(0){
        val.clear();
    }
}tr2[N];
void build2(int l,int r,int&cur){
    tr2[cur=(++tot)]=SgtNode2(l,r);
    if(l==r)
        return;
    int mid=midpoint(l,r);
    return build2(l,mid,tr2[cur].ls),build2(mid+1,r,tr2[cur].rs);
}
void modify2(int pos,array<int,2>val,int cur){
    while(!tr2[cur].val.empty()&&tr2[cur].val.back()[0]<=val[0])
        tr2[cur].val.pop_back();
    tr2[cur].val.push_back(val);
    if(tr2[cur].l==tr2[cur].r)
        return;
    int mid=midpoint(tr2[cur].l,tr2[cur].r);
    if(pos<=mid)
        modify2(pos,val,tr2[cur].ls);
    else
        modify2(pos,val,tr2[cur].rs);
    return;
}
int query2(int l,int r,int x,int cur){
    if(l<=tr2[cur].l&&tr2[cur].r<=r){
        tr2[cur].val.push_back({0,x});
        int ll=0,rr=tr2[cur].val.size()-1,ret;
        while(ll<rr){
            int mid=midpoint(ll,rr);
            if(tr2[cur].val[mid][1]>=x)
                rr=mid;
            else
                ll=mid+1;
        }
        ret=tr2[cur].val[rr][0];
        tr2[cur].val.pop_back();
        return ret;
    }
    int mid=midpoint(tr2[cur].l,tr2[cur].r),ret=0;
    if(l<=mid)
        ret=max(ret,query2(l,r,x,tr2[cur].ls));
    if(mid<r)
        ret=max(ret,query2(l,r,x,tr2[cur].rs));
    return ret;
}
void calc2(){
    sort(a+1,a+n+1,[](array<int,4>x,array<int,4>y)->bool{
        return x[1]<y[1];
    });
    build2(-X,X,rt);
    for(int i=1;i<=n;i++){
        auto[x,y,e,s]=a[i];
        int val=s+query2(max(x-e,-X),min(x+e,X),y-e,rt);
        modify2(x,{val,y},rt);
        ans=max(ans,val);
    }
    return print("{}",ans);
}
string program(){
    cin>>n>>h;
    for(int i=1,x,y,s,e;i<=n;i++){
        cin>>x>>y>>s>>e;
        a[i]={x,y,e,s};
        if(i==1)
            E=e;
        else if(e!=E)
            isEsame=0;
    }
    if(isEsame)
        calc1();
    else
        calc2();
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
