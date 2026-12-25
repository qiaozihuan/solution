先考虑区间长度 $len\ge 3$ 时如何求操作次数。

首先，考虑应该归位到哪一个桶，直觉上肯定要归位到区间最大值 $mx$ 所属的桶，然而，如果剩下的元素之和是奇数则会浪费 **$1$ 次操作**，因此，我们把严格次大值所属的桶也列为候选之一。

注意：**当区间内 $a_i$ 均为 $1$ 时，可能会归位到空桶中，这部分可能需要特判。**（此时操作次数为 $\lfloor\dfrac{len}{2}\rfloor$）

考虑如何归位，先考虑余下部分和是偶数的情况，设这部分最大值为 $mx$，和为 $sum$。

我们分析操作次数的上界，有一个显然的下界是 $\dfrac{sum}{2}$，但在 $mx$ 特别大时是错的，而这时也有一个下界是 $mx$。（因为这里面的每一个元素都要操作一遍）

现在我们通过构造说明真实的下界是 $\max(\dfrac{sum}{2},mx)$。

如果 $2mx\le sum$，考虑一个贪心，每次选取最大，次大元素所对的桶进行归位，可以归纳证明其正确性。

否则，可以对最大值所在的桶进行操作直到可以使用上述贪心，可知此时操作次数为 $mx-\dfrac{sum}{2}+\dfrac{sum}{2}=mx$。

因此，上述结论成立。

对于 $sum$ 是奇数的情况，需要对归位到的桶进行 $1$ 次操作，为了缩减 $mx$，应把另一个桶设为 $mx$ 所在的桶。然后就变成了 $sum$ 是偶数的情况，直接做即可。

在实现上可以直接让 $mx$ 减 $1$，因为在 $mx$ 成为答案时能取到 $mx$ 的位置**唯一**，不会影响 $mx$ 的取值。

接下来考虑 $len=1,2$。

对于 $len=1$，不用进行任何操作。

对于 $len=2$，进行最多两次操作直到规约成 $len=3$ 的情况，要注意两个元素的值分别为 $1,2$ 时无解。

考虑优化，需要使用数据结构维护 $len\ge 3$ 部分的计算过程，发现我们关心只关心区间和，区间最大值，区间次大值和区间严格次大值。使用自己喜欢的数据结构维护即可。

下面的代码在 $len\le 5$ 时使用 $O(len)$ 暴力，否则使用数据结构优化，可能比较麻烦。

代码：

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define mk make_pair
#define ll long long
using namespace std;
const int N=3e5+10;
int n,q;
int a[N];
ll s[N];
struct ds{
    pii Max(pii a,pii b){
        if(a.fi==b.fi) return mk(a.fi,max(a.se,b.se));
        if(a.fi<b.fi) swap(a,b);return mk(a.fi,max(a.se,b.fi));
    }
    pii T[N][22];int lg[N];
    void init(){
        for(int i=2;i<=n;i++) lg[i]=lg[i/2]+1;
        for(int i=1;i<=n;i++) T[i][0]=mk(a[i],0);
        for(int j=1;j<=19;j++){
            for(int i=1;i+(1<<j)-1<=n;i++){
                T[i][j]=Max(T[i][j-1],T[i+(1<<(j-1))][j-1]);
            }
        }
    }
    pii qry(int l,int r){
        if(l>r) return mk(0,0);
        int v=lg[r-l+1];
        return Max(T[l][v],T[r-(1<<v)+1][v]);
    }
}ds;
struct ds2{
    pii T[N][22];int lg[N];
    void init(){
        for(int i=2;i<=n;i++) lg[i]=lg[i/2]+1;
        for(int i=1;i<=n;i++) T[i][0]=mk(a[i],i);
        for(int j=1;j<=19;j++){
            for(int i=1;i+(1<<j)-1<=n;i++){
                T[i][j]=max(T[i][j-1],T[i+(1<<(j-1))][j-1]);
            }
        }
    }
    pii qry(int l,int r){
        if(l>r) return mk(0,0);
        int v=lg[r-l+1];
        return max(T[l][v],T[r-(1<<v)+1][v]);
    }
}ds2;
ll calc(ll sum,ll mx){
    ll ans=0;
    if((sum+mx)%2==0){
        ans+=max(mx,(sum+mx)/2);
    }else{
        sum+=2;mx--;ans++;
        if(mx<2) sum+=mx-2,mx=2;
        ans+=max(mx,(sum+mx)/2);
    }return ans;
}
ll solve(vector<int> vec){
    sort(vec.begin(),vec.end());ll ans=0;
    if(vec.size()==1) return 0;
    if(vec.back()==1) return vec.size()/2;
    if(vec.size()==2){
        if(vec[0]==1&&vec[1]==1) return 1;
        if(vec[0]==1&&vec[1]==2) return -1;
        vec[0]--;vec[1]--;vec.push_back(2);ans++;
        if(!vec[0]) vec[1]--,vec[2]--,vec[0]=2,ans++;
    }
    sort(vec.begin(),vec.end());
    ll sum=0,mx=0,res=1e18;for(auto ed:vec) sum+=ed;
    int val=vec.back();vec.pop_back();
    sum=0;for(auto ed:vec) sum+=ed;
    mx=vec.back();sum-=mx;
    //cout<<sum<<' '<<mx<<endl;
    res=min(res,calc(sum,mx));
    for(int i=0;i<vec.size();i++){
        if(vec[i]==val-1&&(sum+mx)%2!=0){
            swap(vec[i],val);
            break;
        }
    }sort(vec.begin(),vec.end());
    sum=0;for(auto ed:vec) sum+=ed;
    mx=vec.back();sum-=mx;
    res=min(res,calc(sum,mx));
    return ans+res;
}
void slv(){
    cin>>n>>q;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=n;i++) s[i]=s[i-1]+a[i];
    ds.init();ds2.init();
    for(int i=1;i<=q;i++){
        int l,r;cin>>l>>r;
        if(r-l+1<=5){
            vector<int> vec;
            for(int j=l;j<=r;j++) vec.push_back(a[j]);
            cout<<solve(vec)<<'\n';
        }else{
            pii mx=ds.qry(l,r),mx2=ds2.qry(l,r);
            int tmx=max(ds.qry(l,mx2.se-1).fi,ds.qry(mx2.se+1,r).fi);
            ll sum=s[r]-s[l-1];
            ll ans=calc(sum-tmx-mx.fi,tmx);
            ans=min(ans,calc(sum-mx.fi-mx.se,mx.fi));
            //cout<<mx.fi<<' '<<mx.se<<endl;
            cout<<ans<<'\n';
            /*
            vector<int> vec;
            for(int j=l;j<=r;j++) vec.push_back(a[j]);
            for(auto ed:vec) cout<<ed<<' ';cout<<endl;
            cout<<solve(vec)<<'\n';
            */
        }
    }
}

int main(){
    //freopen("c.in","r",stdin);
    //freopen("c.out","w",stdout);
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int t;cin>>t;while(t--) slv();
    return 0;
}
```
