# 思路

超级二合一题。思维难度很低。

分类讨论 $t(l,r)$ 在原串中的出现。

第一种情况，原来 $s$ 中只含有一个 $t$，删除了之后左右两段拼成了一个 $t$。那么相当于 $t$ 是形如 `AABB` 串的中间的 `AB`，要寻找最长的 `AABB` 串，这就纯和优秀的拆分一样了。计算 $f_i,g_i$ 表示以 $i$ 结尾/开头，最长的形如 `AA` 的串，答案就是 $\max f_i+g_{i+1}$。计算时枚举一个 $len$ 表示 `AA` 的一个 `A` 的长度，然后我们把 $len,2\times len,3\times len \dots$ 这些位置设为关键点位置。这样每个长为 $2\times len$ 的 `AA` 串必然恰好包含两个关键位置。然后每两个关键点之间用 SA 计算两侧最长扩展的距离。这样我们有 $n\log n$ 个区间赋值操作。这里方法超级多，说一下我的。我们再弄个 multiset 维护，一个区间操作拆成在 $L$ 加入一个 $len$，在 $R+1$ 删除一个 $len$，更新完之后查询最大值作为这个位置的 $f/g$ 即可。复杂度 $O(n\log^2 n)$。

否则相当于查询 $s$ 中出现多次的字符串的长度最大值，又是个板子。跟洛谷上的 SAM 板子是雷同的问题。SAM $O(n)$ 可以直接做完。但是由于我想写个哈希练练手，于是想了个哈希做法。二分答案后，每次把所有长度为 $len$ 的子串插入一个 set，里面存 pair，一维哈希值，一维是串的出现位置。查询是否有相同且位置相差大于等于 $len$ 的串即可。复杂度 $O(n\log^2 n)$。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=1e5+5;
typedef long long ll;
int n;
string s;
namespace type1{
    constexpr ll base=20081023,MOD1=1e9+7,MOD2=1e9+9;
    struct num{
        ll val1,val2;
        inline num(ll a=0,ll b=0){val1=a,val2=b;}
        inline bool operator < (const num &b)const{
            if(val1!=b.val1)return val1<b.val1;
            else return val2<b.val2;
        }
    }h[N],pw[N];
    inline num operator + (num a,num b){return num((a.val1+b.val1)%MOD1,(a.val2+b.val2)%MOD2);}
    inline num operator - (num a,num b){return num((a.val1-b.val1+MOD1)%MOD1,(a.val2-b.val2+MOD2)%MOD2);}
    inline num operator * (num a,num b){return num((a.val1*b.val1)%MOD1,(a.val2*b.val2)%MOD2);}
    set<pair<num,int> > ss;
    inline bool check(int mid){
        ss.clear();
        for(int i=n-mid+1;i>=1;i--){
            num Hash=h[i+mid-1]-h[i-1]*pw[mid];
            auto it=ss.upper_bound({Hash,i});
            if(it!=ss.end()&&it->first.val1==Hash.val1&&it->first.val2==Hash.val2&&it->second>=i+mid)return 1;
            ss.insert({Hash,i});
        }
        return 0;
    }
    inline ll calc(){
        pw[0]=num(1,1);
        num unit(base,base);
        for(int i=1;i<=n;i++)pw[i]=pw[i-1]*unit;
        for(int i=1;i<=n;i++)h[i]=(h[i-1]*unit)+num(s[i],s[i]);
        int l=0,r=n/2,mid,ans=0;
        while(l<=r){
            mid=l+r>>1;
            if(check(mid))ans=mid,l=mid+1;
            else r=mid-1;
        }
        return ans;
    }
}
namespace type2{
    struct SA{
        int sa[N],rk[N],sa2[N],rk2[N],h[N],buc[N],lg2[N],st[20][N];
        inline void figure(string s){
            memset(buc,0,sizeof(buc));
            int V=127;
            for(int i=1;i<=n;i++)buc[rk2[i]=s[i]]++;
            for(int i=1;i<=V;i++)buc[i]+=buc[i-1];
            for(int i=n;i>=1;i--)sa[buc[rk2[i]]--]=i;
            V=0;
            for(int i=1;i<=n;i++){
                if(rk2[sa[i]]!=rk2[sa[i-1]])V++;
                rk[sa[i]]=V;
            }
            for(int h=1;h<n;h<<=1){
                int tmp=0;
                for(int i=n-h+1;i<=n;i++)sa2[++tmp]=i;
                for(int i=1;i<=n;i++)if(sa[i]-h>0)sa2[++tmp]=sa[i]-h;
                fill(buc,buc+V+3,0);
                for(int i=1;i<=n;i++)buc[rk[i]]++;
                for(int i=1;i<=V;i++)buc[i]+=buc[i-1];
                for(int i=n;i>=1;i--)sa[buc[rk[sa2[i]]]--]=sa2[i];
                memcpy(rk2,rk,(n+3)*sizeof(int));
                V=0;
                for(int i=1;i<=n;i++){
                    if(rk2[sa[i]]!=rk2[sa[i-1]]||rk2[sa[i]+h]!=rk2[sa[i-1]+h])V++;
                    rk[sa[i]]=V;
                }
                if(V==n)break;
            }
            h[1]=0;
            int tmp=0;
            for(int i=1;i<=n;i++){
                if(rk[i]==1)continue;
                if(tmp>0)tmp--;
                while(i+tmp<=n&&sa[rk[i]-1]+tmp<=n&&s[i+tmp]==s[sa[rk[i]-1]+tmp])tmp++;
                h[rk[i]]=tmp;
            }
            lg2[0]=-1;
            for(int i=1;i<=n;i++)lg2[i]=lg2[i>>1]+1;
            for(int i=1;i<=n;i++)st[0][i]=h[i];
            for(int p=1;p<=19;p++)
                for(int i=1;i+(1<<p)-1<=n;i++)
                    st[p][i]=min(st[p-1][i],st[p-1][i+(1<<p-1)]);
        }
        inline int lcp(int x,int y){
            if(x==y)return n-x+1;
            int l=rk[x],r=rk[y];
            if(l>r)swap(l,r);
            l++;
            int p=lg2[r-l+1];
            return min(st[p][l],st[p][r-(1<<p)+1]);
        }
    }pre,suf;
    ll f[N],g[N];
    multiset<int> ss;
    typedef pair<int,int> pii;
    #define fi first
    #define se second
    vector<pii> opf[N],opg[N];
    inline ll calc(){
        pre.figure(s);
        for(int i=1;i<=n/2;i++)swap(s[i],s[n-i+1]);
        suf.figure(s);
        for(int len=1;len<=n/2;len++){
            for(int i=len;i+len<=n;i+=len){
                int j=i+len;
                int s1=suf.lcp(n-i+1,n-j+1),s2=pre.lcp(i,j);
                if(s1+s2-1>=len){
                    int L=i-s1+1,R=j+s2-2*len;
                    L=max(L,i-len+1),R=min(R,i);
                    if(L<=R)opg[L].push_back({len,1}),opg[R+1].push_back({len,-1});
                    L=i-s1+2*len,R=j+s2-1;
                    L=max(L,j),R=min(R,j+len-1);
                    if(L<=R)opf[L].push_back({len,1}),opf[R+1].push_back({len,-1});
                }
            }
        }
        ss.insert(0);
        for(int i=1;i<=n;i++){
            for(pii pr:opf[i]){
                if(pr.se==1)ss.insert(pr.fi);
                else{
                    auto iter=ss.find(pr.fi);
                    ss.erase(iter);
                }
            }
            f[i]=*prev(ss.end());
        }
        ss.clear();
        ss.insert(0);
        for(int i=1;i<=n;i++){
            for(pii pr:opg[i]){
                if(pr.se==1)ss.insert(pr.fi);
                else{
                    auto iter=ss.find(pr.fi);
                    ss.erase(iter);
                }
            }
            g[i]=*prev(ss.end());
        }
        ll ans=0;
        for(int i=1;i<n;i++)ans=max(ans,f[i]+g[i+1]);
        return ans;
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>s;
    n=s.size();
    s="$"+s;
    ll ans1=type1::calc(),ans2=type2::calc();
    cout<<max(ans1,ans2);
    return 0;
}
```
