**注意到 $f_i$ 只有 $n$ 种与其和值域的强联系**，考虑从值域切入，也就是我们对于 $x=0 \sim n-1$ 依次考察 $f_i=x$ 的所有 $i$。

设当前在考察所有 $f_i=0$ 的 $i$，$f_i=0$ 的条件是不存在 $j<i$ 满足 $f_j=0$ 且 $j$ 能贡献到 $i$，看似这个问题不好处理所以**考虑求出这个问题的一部分**比如说找到第一个 $f_i=0$ 的 $i$，容易发现这个 $i$ 就是 $1$，接下来我们考虑找到下一个 $f_i=0$ 第一个 $i$，不难发现只需要把 $1$ 能贡献到的位置删去后找最小的还存在的位置即可，所以可以考虑设计如下算法：

不断找到最小的没被删去的位置 $x$，将 $f_x$ 设为 $0$ 然后删去 $x$ 以及 $x$ 能贡献到的所有位置。

找出 $f_i=1$ 的位置的过程类似，我们拿走所有 $f_i=0$ 的位置后跑上面的算法即可。而 $f_i=x$ 的过程也是类似的。

考察现在我们要支持什么过程，最开始平面上有 $n$ 个点，每次取出最小的还存在并且没被 ban 掉的点，求出这个点的 $f$ 并将其删掉，然后 ban 掉平面上一个形如下面的矩形内所有点：

![](https://cdn.luogu.com.cn/upload/image_hosting/pw4fhfyf.webp)

当找不出没被 ban 掉的点时就需要把前面的矩形全部删掉。

注意到每次 ban 掉的矩形两维都**不是平凡的区间而是前缀或者后缀**，从这点入手考虑若干个矩形的并形如一个阶梯：

![](https://cdn.luogu.com.cn/upload/image_hosting/c18w5o9f.webp)

容易通过 odt 维护这个阶梯的形态，具体而言只需要维护 $O(n)$ 次加入或者删除下面的图形：

![](https://cdn.luogu.com.cn/upload/image_hosting/9z9yss8i.webp)

维护这个图形内的最小编号点以及删除一个点（如果你想避免一个位置有多个点，可以故意把所有坐标离散成互不相同的）可以使用树套树维护，时间复杂度 $O(n \log^2 n)$，可能需要精细实现，具体可以看代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 5e5+114;
int X[maxn],Y[maxn],n;
int m;
array<int,3> b[maxn];
int f[maxn];
const int inf = 1e9+114;
int tr[maxn*200];
int ls[maxn*200],rs[maxn*200];
int tot;
void pushup(int cur){
    if(cur==0) return ;
    tr[cur]=inf;
    if(ls[cur]!=0) tr[cur]=min(tr[cur],tr[ls[cur]]);
    if(rs[cur]!=0) tr[cur]=min(tr[cur],tr[rs[cur]]);
}
void Ins(int &cur,int lt,int rt,int pos,int v){
    if(cur==0) cur=++tot,tr[cur]=inf;
    if(lt==rt){
        tr[cur]=v;
        return ;
    }
    int mid=(lt+rt)>>1;
    if(pos<=mid) Ins(ls[cur],lt,mid,pos,v);
    else Ins(rs[cur],mid+1,rt,pos,v);
    pushup(cur);
}
void Del(int cur,int lt,int rt,int pos,int v){
    if(lt==rt){
        tr[cur]=inf;
        return ;
    }
    int mid=(lt+rt)>>1;
    if(pos<=mid) Del(ls[cur],lt,mid,pos,v);
    else Del(rs[cur],mid+1,rt,pos,v);
    pushup(cur);
}
int Ask(int cur,int lt,int rt,int l,int r){
    if(rt<l||r<lt||r<l||cur==0) return inf;
    if(l<=lt&&rt<=r) return tr[cur];
    int mid=(lt+rt)>>1;
    return min(Ask(ls[cur],lt,mid,l,r),Ask(rs[cur],mid+1,rt,l,r));
}
int root[maxn];
void ins(int x,int y,int c){
    while(y<=m){
        Ins(root[y],1,m,x,c);
        y+=(y&(-y));
    }
}
void del(int x,int y,int c){
    while(y<=m){
        Del(root[y],1,m,x,c);
        y+=(y&(-y));
    }
}
int ask(int xl,int xr,int y){
    int res=inf;
    while(y>0){
        res=min(res,Ask(root[y],1,m,xl,xr));
        y-=(y&(-y));
    }
    return res;
}
set< array<int,3> > odt;
multiset<int> Ans;
void insd(int l,int r,int v){
    Ans.insert(ask(l,r,v-1));
    odt.insert({l,r,v});
}
void deld(int l,int r,int v){
    Ans.erase(Ans.find(ask(l,r,v-1)));
    odt.erase({l,r,v});
}
array<int,3> Find(int pos){
    auto it=odt.lower_bound({pos,-inf,-inf});
    if(it==odt.end()||(*it)[0]!=pos) it--;
    return (*it);
}
void Cut(int pos){
    if(pos==0||pos==m) return ;
    array<int,3> now=Find(pos);
    if(now[1]==pos) return ;
    deld(now[0],now[1],now[2]);
    insd(now[0],pos,now[2]);
    insd(pos+1,now[1],now[2]);
}
void Cover(int l,int r,int v){
    auto it=odt.lower_bound({l,-inf,-inf});
    if(it==odt.end()||(*it)[0]!=l) it--;
    vector< array<int,3> > vec;
    while(it!=odt.end()&&(*it)[1]<=r){
        vec.push_back(*it);
        it++;
    }
    for(array<int,3> now:vec) deld(now[0],now[1],now[2]);
    insd(l,r,v);
}
void chkmin(int r,int v){
    Cut(r);
    auto it=odt.lower_bound({r+1,-inf,-inf});
    it--;
    vector< array<int,3> > vec;
    while((*it)[2]>v){
        vec.push_back(*it);
        if(it==odt.begin()) break;
        it--;
    }
    int l=m+1;
    for(array<int,3> now:vec) deld(now[0],now[1],now[2]),l=min(l,now[0]);
    insd(l,r,v);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>X[i];
    }
    for(int i=1;i<=n;i++){
        cin>>Y[i];
        Y[i]+=X[i];
        b[++m]={X[i],i,0},b[++m]={Y[i],i,1};
    }
    sort(b+1,b+m+1);
    for(int i=1;i<=m;i++){
        if(b[i][2]==0){
            X[b[i][1]]=i;
        }else{
            Y[b[i][1]]=i;
        }
    }
    for(int i=1;i<=n;i++){
        ins(X[i],Y[i],i);
    }
    int mex=0;
    insd(1,m,m+1);
    for(int i=1;i<=n;i++){
        int pos=(*Ans.begin());
        if(pos>n){
            //清空 odt
            odt.clear();
            Ans.clear();
            mex++;
            insd(1,m,m+1);
            pos=(*Ans.begin());
        }
        f[pos]=mex;
        array<int,3> res=Find(X[pos]);
        deld(res[0],res[1],res[2]);
        del(X[pos],Y[pos],pos);
        insd(res[0],res[1],res[2]);
        int lt=1,rt=m+1;
        while(lt+1<rt){
            int mid=(lt+rt)>>1;
            if(b[mid][0]<=b[Y[pos]][0]) lt=mid;
            else rt=mid;
        }
        int y=lt;
        lt=0,rt=m;
        while(lt+1<rt){
            int mid=(lt+rt)>>1;
            if(b[mid][0]>=b[X[pos]][0]) rt=mid;
            else lt=mid;
        }
        int x=rt;
        chkmin(y,x);
    }
    for(int i=1;i<=n;i++) cout<<f[i]<<" ";
    return 0;
}
```
