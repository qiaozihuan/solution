复制自我的[板刷 Ynoi easy round 2014/2015 学习笔记](https://www.luogu.com.cn/article/krg98o52/)。

做了 12 小时，我人格要崩坏了。。。

卡多久就能看多久脸红的珂朵莉。

算法：分块+排序+二分。

首先区间修改，查询区间小于 k 的个数，可以通过归并二分达到 $O(n \sqrt{n\log_2 n})$ 解决，不会的去学一下数列分块入门 2。

但是一次修改对于不同长度的线段树节点的修改不同。

先是一个 trick，线段树的所有节点只有约 $2 \log_2 n$ 个不同的长度。

对于每种长度开个序列，总共约 30 个序列，放入对应长度的线段树节点，每个都进行分块预处理，显然一个序列中的每个节点都互不相交。

现在每个序列包含的节点的长度相同，若修改所有被修改区间完全包含的点，所加的值是一样的。

此时的修改操作在每个序列上相当于中间被完全包含的节点的区间修改和两端的单点修改。

记得特判修改区间是否被一个节点完全包含，若是改成仅一个单点修改。

查询就枚举长度，查询被完全包含的点的权值是否满足条件。

那么现在的时间复杂度是 $O(n\log_2n\sqrt{n\log_2n})$，也就是在一个序列上的复杂度乘上序列个数。

但显然这个序列对应的长度越长，包含的点就越少，所以是一定不会吃满复杂度，实际大概为：
$$
\mathcal{O}\Bigl( \sum_i \sqrt{\frac{n^3}{2^i} \bigl(\log_2 n - i\bigr)} \,\Bigr)
$$

通过猜测感受相信和写代码算一下值发现这坨大的其实只比 $O(n \sqrt{n\log_2 n})$ 大个小常数，可以直接当做近似。

内存分配就是因人而异的，但一个好的内存分配会让你的代码又快有好写。

根本不卡常甚至可以 `#define int long long`。

```cpp
#include<bits/stdc++.h>
#define ls o<<1
#define rs o<<1|1
#define int long long
using namespace std;
const int N=1e5+5;
long long a[N<<2];
int mp[N],Num,K,L[3000],R[3000],c1[3000],c2[3000],laz[3000],b[N<<2],belong[N<<2],w[N<<2],LL[N<<2],RR[N<<2],Len[40],tot;
vector < int > vec[40];
inline void build(int l,int r,int o){
    LL[o]=l,RR[o]=r;
    if (!mp[r-l+1]) Len[mp[r-l+1]=++tot]=r-l+1;
    vec[mp[r-l+1]].push_back(o);
    if (l==r) return ;
    int mid=(l+r)>>1;
    build(l,mid,ls),build(mid+1,r,rs);
}//初始化
inline void build_block(vector < int > a){
    int n=a.size(),B=max((int)sqrt(log2(n)*n),1ll),num=(n+B-1)/B;
    for (int i=1;i<=num;i++){
        L[i+Num]=(i-1)*B+K+1;
        R[i+Num]=i*B+K;
    }
    R[Num+num]=K+n;
    for (int i=Num+1;i<=Num+num;i++){
        for (int j=L[i];j<=R[i];j++){
            w[a[j-K-1]]=j;
            b[j]=j;
            belong[j]=i;
        }
    }
    Num+=num,K+=n;
}//把多个序列全部合在一块
inline int get_l(int x,int k){
    int l=0,r=vec[x].size()-1,ret=vec[x].size();
    while (l<=r){
        int mid=(l+r)>>1;
        if (LL[vec[x][mid]]>=k) r=mid-1,ret=mid;
        else l=mid+1;
    }
    return ret;
}//找左端点
inline int get_r(int x,int k){
    int l=0,r=vec[x].size()-1,ret=vec[x].size();
    while (l<=r){
        int mid=(l+r)>>1;
        if (RR[vec[x][mid]]>k) r=mid-1,ret=mid;
        else l=mid+1;
    }
    return ret;
}//找右端点
inline void change(int x,int k){
    a[x]+=k;
    int bel=belong[x];
    if (k>0){
        for (int i=L[bel];i<R[bel];i++) if (a[b[i]]>a[b[i+1]]) swap(b[i],b[i+1]);
    }else{
        for (int i=R[bel]-1;i>=L[bel];i--) if (a[b[i]]>a[b[i+1]]) swap(b[i],b[i+1]);
    }//单点修改用冒泡蠕动就行
}
inline void change(int x,int y,int k){
    if (x>y) return ;
    if (belong[x]==belong[y]){
        int len1=0,len2=0;
        for (int i=L[belong[x]];i<=R[belong[x]];i++){
            int id=b[i];
            if (x<=id&&id<=y) a[id]+=k,c2[++len2]=id;
            else c1[++len1]=id;
        }//记得放c1 c2时按权值从小到大加入。。这是个悲伤的故事
        int l=1,r=1;
        for (int i=L[belong[x]];i<=R[belong[x]];i++){
            if (l>len1) b[i]=c2[r++];
            else if (r>len2) b[i]=c1[l++];
            else{
                if (a[c1[l]]<a[c2[r]]) b[i]=c1[l++];
                else b[i]=c2[r++];
            }
        }//归并板
        return ;
    }
    int len1=0,len2=0;
    for (int i=L[belong[x]];i<=R[belong[x]];i++){
        int id=b[i];
        if (x<=id) a[id]+=k,c2[++len2]=id;
        else c1[++len1]=id;
    }
    int l=1,r=1;
    for (int i=L[belong[x]];i<=R[belong[x]];i++){
         if (l>len1) b[i]=c2[r++];
        else if (r>len2) b[i]=c1[l++];
        else{
            if (a[c1[l]]<a[c2[r]]) b[i]=c1[l++];
            else b[i]=c2[r++];
        }
    }//同上
    len1=0,len2=0;
    for (int i=L[belong[y]];i<=R[belong[y]];i++){
        int id=b[i];
        if (id<=y) a[id]+=k,c2[++len2]=id;
        else c1[++len1]=id;
    }
    l=1,r=1;
    for (int i=L[belong[y]];i<=R[belong[y]];i++){
         if (l>len1) b[i]=c2[r++];
        else if (r>len2) b[i]=c1[l++];
        else{
            if (a[c1[l]]<a[c2[r]]) b[i]=c1[l++];
            else b[i]=c2[r++];
        }
    }//同上
    for (int i=belong[x]+1;i<=belong[y]-1;i++) laz[i]+=k;//整块修改打懒标记
}
inline int gbc(int l,int r,int k){
    if (belong[l]==belong[r]){
        int ret=0;
        for (int i=l;i<=r;i++){
            if (a[i]+laz[belong[l]]<=k) ret++;
        }//散块暴力
        return ret;
    }
    int bel_l=belong[l],bel_r=belong[r],ret=0;
    for (int i=l;i<=R[bel_l];i++){
        if (a[i]+laz[bel_l]<=k) ret++;
    }
    for (int i=L[bel_r];i<=r;i++){
        if (a[i]+laz[bel_r]<=k) ret++;
    }//散块暴力
    for (int i=bel_l+1;i<bel_r;i++){
        int ll=L[i],rr=R[i],S=ll-1;
        while (ll<=rr){
            int mid=(ll+rr)>>1;
            if (a[b[mid]]+laz[i]<=k) ll=mid+1,S=mid;
            else rr=mid-1;
        }
        ret+=(S-L[i]+1);
    }//整块二分
    return ret;
}
signed main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    int n,m;cin>>n>>m;
    build(1,n,1);
    for (int x=1;x<=tot;x++){
        build_block(vec[x]);
    }
    while (m--){
        int opt,x,y,z;cin>>opt>>x>>y>>z;
        if (opt==1){
            for (int k=1;k<=tot;k++){
                int ll=get_l(k,x),rr=get_r(k,y),len=Len[k];
                if (ll>rr){
                    change(w[vec[k][rr]],(y-x+1)*z);
                    continue;
                }//特判修改操作被完全包含
                if (ll>0&&LL[vec[k][ll-1]]+len>x) change(w[vec[k][ll-1]],z*(LL[vec[k][ll-1]]+len-x));//判断左边是否有部分相交的序列单点修改
                if (rr!=vec[k].size()&&LL[vec[k][rr]]<=y) change(w[vec[k][rr]],(y-LL[vec[k][rr]]+1)*z);//判断右边
                if (ll!=vec[k].size()&&rr>0&&ll<=rr-1) change(w[vec[k][ll]],w[vec[k][rr-1]],len*z);//被完全包含的区间修改
            }
        }else{
            int ret=0;
            for (int i=1;i<=tot;i++){
                int ll=get_l(i,x),rr=get_r(i,y)-1;
                if (ll>rr) continue;
                ret+=gbc(w[vec[i][ll]],w[vec[i][rr]],z);
            }//朴素查询
            cout<<ret<<'\n';
        }
    }
    return 0;
}
```
