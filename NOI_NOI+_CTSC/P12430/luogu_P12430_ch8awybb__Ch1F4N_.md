考虑一个暴力做法，我们直接猜每次把 $\max$ 最小的相邻对合并即可。

然而这样其实不对，手摸一组全部相同的数据后，你发现你需要优先选择最靠前的相邻对。

考虑更好的刻画我们在干啥，我们希望将找出相邻 $\max$ 最小相邻对这个过程更加直观，于是不妨记 $b_i = \max(a_i,a_{i+1})$，我们的操作实际上是选择最靠前的最小 $b_i$ 将其删掉后将 $b_{i-1},b_{i+1}$ 与 $b_i+1$ check max。

现在回过头看这个为啥是对的，你发现对于最小的 $b_i$ 将其删掉只会对同样是值最小的 $b_i$ 产生影响，而现在不删后面如果这个位置被影响了再删就会产生更大的影响，所以应该现在删掉，对于一段连续的最小 $b_i$ 显然是从前往后删所新产生的 $b_{i}+1$ 最少，并且你发现最少数量恰好是原 $b_i$ 数量的一半下取整。

于是得到了一个更有前途的做法，将 $b_i$ 分成若干连续段，每次取出最小的连续段长度减半并让值增加 $1$，然后能合并连续段就合并。

先对全局从大往小将每个数的连续段找出来建一个广义笛卡尔树状物。并处理出每个点对其父亲的贡献。

考虑对于区间怎么算，不妨设区间最大值为 $u$，先找出全局处理出来的 $u$ 的连续段，区间内完整包含的处理权值为 $u$ 的情况的广义笛卡尔树上点的贡献可以通过前缀和预处理与二分计算出来，现在问题是对于没有被完整包含的点计算贡献。

注意到这些不完整部分形如一个前缀后缀，并且贡献在固定一个端点时显然关于另一个端点存在单调性，所以考虑对着贡献大小找做法。

关键结论，所有点的贡献之和是 $O(n)$ 量级的。

考虑计算贡献的方式，一个点所有非最大值类型儿子的贡献除掉至少 $2$ 后加和，再加上最大值类型儿子的数量。

不妨令 $Q_i$ 表示第 $i$ 层贡献和，有 $Q_i \leq \frac{Q_{i+1}}{2}+w_i$，其中 $\sum w_i = n$，有 $\sum Q_i = \sum w_i \times \sum_{j=0}^{i-1} 2^{-j} \leq 2 \times \sum w_i = 2 \times n$。

所以我们考虑对于每个结点处理出使得其贡献为 $i$ 的最短前缀最短后缀，这个又该怎么处理呢。

注意到我们是在树这个特殊的结构上处理问题，考虑利用树形结构从下往上求解。

知道一个点所有儿子的分界点后，可以考虑到由于暴力计算贡献的方式是先将儿子做完然后合并儿子上的连续段再处理其对父亲的贡献，所以一个结点的前后缀对父亲的贡献就是其对自己的贡献除以 $2$ 的若干次方下取整，因此其对父亲贡献的分界点就是对自己贡献的分界点进行若干次合并后的结果，注意到每次合并分界点数量减半故可以暴力合并，然后将所有儿子的分界点按顺序拼接即可，总复杂度是 $O(\sum Q_i) = O(n)$。

询问只需要求出区间最大值再二分出包含的广义笛卡尔树上结点范围即可，由于我用了 ST 表所以时间复杂度是 $O((n+q) \log n)$。


```cpp
#include<bits/stdc++.h>
#define ve vector
#define fst first
#define scd second
#define pb push_back
using namespace std;
const int maxn = 1e6+114;
int b[maxn],a[maxn],n,q;
ve<int> pos[maxn];
const int maxs = 3e5+114;
int st[maxs][20];
int lg[maxs];
void ST(){
    for(int i=1;i<n;i++){
        st[i][0]=a[i];
    }
    for(int j=1;j<20;j++){
        for(int i=1;i+(1<<j)-1<n;i++) st[i][j]=max(st[i][j-1],st[i+(1<<(j-1))][j-1]);
    }
    lg[1]=0;
    for(int i=2;i<n;i++) lg[i]=lg[i/2]+1;
}
int ask(int l,int r){
    int len=lg[r-l+1];
    return max(st[l][len],st[r-(1<<len)+1][len]);
}
ve< pair< pair<int,int>,pair< ve<int>,ve<int> > > > seq[maxn];//[l,r] 前缀后缀贡献变化位置
ve<int> sum[maxn];
pair< ve<int>,ve<int> > build(int l,int r){
    int mx=ask(l,r);
    int lt=-1,rt=pos[mx].size()-1;
    while(lt+1<rt){
        int mid=(lt+rt)>>1;
        if(pos[mx][mid]>=l) rt=mid;
        else lt=mid;
    }
    int beg=rt,tai=rt;
    for(int i=beg;i<pos[mx].size();i++){
        if(pos[mx][i]<=r) tai=i;
        else break;
    }
    ve<int> pre,suf;
    if(pos[mx][beg]!=l){
            auto it=build(l,pos[mx][beg]-1);
            for(int i=ask(l,pos[mx][beg]-1);i<mx;i++){
                pair< ve<int>,ve<int> > nit;
                for(int j=0;j<it.fst.size();j++){
                    if(j&1) nit.fst.pb(it.fst[j]);
                    if((it.fst.size()-j-1)&1) nit.scd.pb(it.scd[j]);
                }
                swap(nit,it);
                if(it.fst.size()==0) break;
            }
            seq[mx].pb(make_pair(make_pair(l,pos[mx][beg]-1),it));
            for(int i=0;i<it.fst.size();i++) pre.pb(it.fst[i]),suf.pb(it.scd[i]);
    }
    for(int i=beg;i<=tai;){
        bool flag=false;
        for(int j=i+1;j<=tai;j++){
            if(pos[mx][j]!=pos[mx][j-1]+1){
                pair< ve<int>,ve<int> > vec;
                for(int k=i;k<j;k++) pre.pb(pos[mx][k]),suf.pb(pos[mx][k]),vec.fst.pb(pos[mx][k]),vec.scd.pb(pos[mx][k]);
                seq[mx].pb(make_pair(make_pair(pos[mx][i],pos[mx][j-1]),vec));
                auto it=build(pos[mx][j-1]+1,pos[mx][j]-1);
                for(int k=ask(pos[mx][j-1]+1,pos[mx][j]-1);k<mx;k++){
                    pair< ve<int>,ve<int> > nit;
                    for(int p=0;p<it.fst.size();p++){
                        if(p&1) nit.fst.pb(it.fst[p]);
                        if((it.fst.size()-p-1)&1) nit.scd.pb(it.scd[p]);
                    }
                    swap(nit,it);
                    if(it.fst.size()==0) break;
                }
                seq[mx].pb(make_pair(make_pair(pos[mx][j-1]+1,pos[mx][j]-1),it));
                for(int k=0;k<it.fst.size();k++) pre.pb(it.fst[k]),suf.pb(it.scd[k]);
                i=j;
                flag=true;
                break;
            }
        }
        if(flag==false){
            pair< ve<int>,ve<int> > vec;
            for(int j=i;j<=tai;j++){
                pre.pb(pos[mx][j]),suf.pb(pos[mx][j]),vec.fst.pb(pos[mx][j]),vec.scd.pb(pos[mx][j]);
            }
            seq[mx].pb(make_pair(make_pair(pos[mx][i],pos[mx][tai]),vec));
            break;
        }
    }
    if(pos[mx][tai]!=r){
            auto it=build(pos[mx][tai]+1,r);
            for(int i=ask(pos[mx][tai]+1,r);i<mx;i++){
                pair< ve<int>,ve<int> > nit;
                for(int j=0;j<it.fst.size();j++){
                    if(j&1) nit.fst.pb(it.fst[j]);
                    if((it.fst.size()-j-1)&1) nit.scd.pb(it.scd[j]);
                }
                swap(nit,it);
                if(it.fst.size()==0) break;
            }
            seq[mx].pb(make_pair(make_pair(pos[mx][tai]+1,r),it));
            for(int i=0;i<it.fst.size();i++) pre.pb(it.fst[i]),suf.pb(it.scd[i]);
    }
    return make_pair(pre,suf);
}
int solve(int l,int r){
    int mx=ask(l,r);
    int lt=-1,rt=seq[mx].size()-1;
    while(lt+1<rt){
        int mid=(lt+rt)>>1;
        if(seq[mx][mid].fst.scd>=l) rt=mid;
        else lt=mid;
    }
    int beg=rt;
    lt=0,rt=seq[mx].size();
    while(lt+1<rt){
        int mid=(lt+rt)>>1;
        if(seq[mx][mid].fst.fst<=r) lt=mid;
        else rt=mid;
    }
    int tai=lt;
    if(beg==tai) return r-l+1;
    int res=sum[mx][tai-1]-sum[mx][beg];
    if(seq[mx][beg].scd.scd.size()>0&&seq[mx][beg].scd.scd.back()>=l){
        lt=-1,rt=seq[mx][beg].scd.scd.size()-1;
        while(lt+1<rt){
            int mid=(lt+rt)>>1;
            if(seq[mx][beg].scd.scd[mid]>=l) rt=mid;
            else lt=mid;
        }
        res+=(seq[mx][beg].scd.scd.size()-1)-rt+1;
    }
    if(seq[mx][tai].scd.fst.size()>0&&seq[mx][tai].scd.fst[0]<=r){
        lt=0,rt=seq[mx][tai].scd.fst.size();
        while(lt+1<rt){
            int mid=(lt+rt)>>1;
            if(seq[mx][tai].scd.fst[mid]<=r) lt=mid;
            else rt=mid;
        }
        res+=lt+1;
    }
    return res;
}
const int top = 1e6;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        cin>>b[i];
    }
    if(n==1){
        while(q--){
            int l,r;
            cin>>l>>r;
            cout<<b[l]<<"\n";
        }
        return 0;
    }
    for(int i=1;i<n;i++) a[i]=max(b[i],b[i+1]),pos[a[i]].pb(i);
    ST();
    build(1,n-1);
    for(int i=0;i<=top;i++){
        if(seq[i].size()>0) sum[i].pb(seq[i][0].scd.fst.size());
        for(int j=1;j<seq[i].size();j++){
            sum[i].pb(sum[i].back()+seq[i][j].scd.fst.size());
        }
    }
    while(q--){
        int l,r;
        cin>>l>>r;
        if(l==r) cout<<b[l]<<"\n";
        else{
            r--;
            int sum=solve(l,r);
            int ans=ask(l,r);
            while(sum>0) ans++,sum/=2;
            cout<<ans<<"\n";
        }
    }
    return 0;
}
```
