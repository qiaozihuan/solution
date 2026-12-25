乐了，柚子厨差不多得了。

感觉是很经典的步骤啊！从思考到代码都很经典。

---------

我们来看看操作的意义，实际上就是删一段区间，然后选出一个子串。首先把选择的字符串分成两种：

1. 原串的子串。
2. 由第一步操作后拼接而成的串。

为什么要分两种呢？因为第一种的操作模式和第二种是不同的。在第一种里，删去一段区间是无效操作，保证这个子串不被删除的情况下我们可以任意删除。

所以对于第一种子串，我们用哈希进行判断，然后统计有多少个区间与子串不交即可。

对于第二种，我们通过扫描统计出每个字符作为 $t$ 的第一个字符时产生的最长前缀 $pre$，与作为 $t$ 最后一个字符时产生的最长后缀 $suf$。

合法答案可以抽象为四元组 $(l,r,lenL,lenR)$，表示以 $l$ 作为 $t$ 的第一个字符，其包含在长为 $lenL$ 的 $t$ 的前缀中，以 $r$ 作为 $t$ 的最后一个字符，其包含在长为 $lenR$ 的 $t$ 的后缀中。四元组需要满足限制 $lenL+lenR=len_t,lenL\le pre_l,lenR\le suf_r,r-l+1\ge len_t$。即合并后为 $t$，不能有不合法的匹配，且原长度不得小于 $t$ 的长度。

由于有 $r-l+1\ge len_t$ 限制的存在，$l$ 对答案的贡献应该在枚举到 $l+m-1$ 时加入。所以我们枚举终点，并延迟加入起点。然后问题变为经典拼接问题，采用线段树维护区间加和区间查询即可。

不要忘了特殊讨论第一种字符串！

```cpp
#include<bits/stdc++.h>
#define ll long long 
#define pre(i,a,b) for(int i=a;i<=b;++i)
#define suf(i,a,b) for(int i=a;i>=b;--i)
using namespace std;
#define endl '\n'
const int N=6e5+5;
const ll base=1331,mod=19260817;
ll n,m;
ll pw[N],S[N],T[N];
string s,t;
ll del(ll a,ll b) { return (((a-b)%mod)+mod)%mod; }
ll Hash(ll *h,int l,int r) {
  return (del(h[r],(l==0?0:h[l-1]*pw[r-l+1])%mod))%mod; 
}
#define ls(u) (u<<1)
#define rs(u) ((u<<1)|1)
#define mid ((l+r)>>1)
ll lt[N<<2],tr[N<<2];
void c(int u,int l,int r,ll val) {
  tr[u]+=val*(r-l+1);
  lt[u]+=val;
}
void pd(int u,int l,int r) {
  c(ls(u),l,mid,lt[u]);
  c(rs(u),mid+1,r,lt[u]);
  lt[u]=0;
}
void add(int fl,int fr,ll val,int u=1,int l=1,int r=m) {
  if(fl<=l&&r<=fr) return c(u,l,r,val);
  if(lt[u]) pd(u,l,r);
  if(mid>=fl) add(fl,fr,val,ls(u),l,mid);
  if(mid<fr) add(fl,fr,val,rs(u),mid+1,r);
  tr[u]=tr[ls(u)]+tr[rs(u)];
}
ll query(int fl,int fr,int u=1,int l=1,int r=m) {
  if(fl<=l&&r<=fr) return tr[u];
  if(lt[u]) pd(u,l,r);
  ll ans=0;
  if(mid>=fl) ans+=query(fl,fr,ls(u),l,mid);
  if(mid<fr) ans+=query(fl,fr,rs(u),mid+1,r);
  return ans;
}
#undef mid
vector<int> pl[N];
void solve() {
  ll ans=0;
  cin>>s>>t;
  n=s.size(),m=t.size();
  if(t.size()==1) {
    pre(i,0,s.size()-1) if(s[i]==t[0]){
      if(i>0) ans+=((i-m)*(i-m+1))/2;
      if(i<n-1) ans+=((n-1-i)*(n-1-i-1))/2;
      ans+=i-m+1;
      ans+=n-1-i;
      ans-=m-1;
    }
    cout<<ans<<endl;
    return ;
  }
  S[0]=s[0]-'a'+1;
  pre(i,1,n-1) S[i]=((S[i-1]*base)+s[i]-'a'+1)%mod;
  T[0]=t[0]-'a'+1;
  pre(i,1,m-1) T[i]=((T[i-1]*base)+t[i]-'a'+1)%mod;
  pw[0]=1;
  pre(i,1,n) pw[i]=(pw[i-1]*base)%mod;
  pre(i,0,n-1) {
    int l=0,r=n;
    while(l<r) {
      int mid=(l+r+1)>>1;
      if(Hash(S,i,i+mid-1)!=Hash(T,0,mid-1)) r=mid-1;
      else l=mid;
    }
    int L=l;
    l=0,r=m;
    while(l<r) {
      int mid=(l+r+1)>>1;
      if(i-mid+1<0||Hash(S,i-mid+1,i)!=Hash(T,m-mid,m-1)) r=mid-1;
      else l=mid;
    }
    int R=l;
    if(R==m) {
      if(i>0) ans+=((i-m)*(i-m+1))/2;
      if(i<n-1) ans+=((n-1-i)*(n-1-i-1))/2;
      ans+=i-m+1;
      ans+=n-1-i;
      ans-=m-1;
    }
    if(L) pl[i+m-1].push_back(L==m?L-1:L);
    for(auto v:pl[i]) add(1,v,1);
    ans+=query(max(m-R,1ll),m);
  }
  cout<<ans<<endl;
}
signed main(){
  ios::sync_with_stdio(false);
  cin.tie(0);cout.tie(0);

  int T=1;
  while(T--) solve();
  
	return 0;
}
```
