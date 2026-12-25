比较典的题目。

首先我们可以考虑枚举我们选择的礼物中快乐值最大的礼物。

我们可以考虑维护一个 set+链表，从大到小加入数，这样我们可以对于每一个数 $i$，找到他前（后）面第 $k$ 个比他大的数在哪里。

找到之后，我们可以枚举 $i$ 前面有多少数比他大。我们使用链表就可以找到所选 $l,r$ 的取值范围，然后我们可以使用 st 表处理我们选出的最大和。

具体的见下图：![](https://cdn.luogu.com.cn/upload/image_hosting/z9l9qjb5.png)

对于上面的细节请见代码。

:::info[完整代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
vector <pair<int,int>> vc;
int st_max[200010][20],st_min[200010][20],lg[200010];
int ask_max(int l,int r){
    int k=lg[r-l+1];
    return max(st_max[l][k],st_max[r-(1<<k)+1][k]);
}
int ask_min(int l,int r){
    int k=lg[r-l+1];
    return min(st_min[l][k],st_min[r-(1<<k)+1][k]);
}
int ask(int ll,int lr,int rl,int rr){
    return ask_max(rl,rr)-ask_min(ll-1,lr-1);
}
int pre[200010],nxt[200010],a[200010],b[200010];
int tmp[110],tmp2[110];
int sum[110],sum2[110];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    int n,k; cin>>n>>k;
    int ans=0,allfu=1;
    for (int i=1; i<=n; i++) lg[i]=log2(i);
    for (int i=1; i<=n; i++){
        cin>>a[i]; b[i]=a[i];
        vc.push_back({a[i],i});
        allfu&=(a[i]<0);
    }
    if (allfu){
        if (k==0){
            int mx=-1e9;
            for (int i=1; i<=n; i++) mx=max(mx,a[i]);
            cout<<mx;
        }
        else cout<<"0";
        return 0;
    }
    for (int i=1; i<=n; i++){
        a[i]+=a[i-1];
    }
    for (int i=0; i<=n; i++){
        st_max[i][0]=a[i];
        st_min[i][0]=a[i];
    }
    for (int i=1; i<20; i++){
        for (int j=0; j+(1<<i)-1<=n; j++){
            st_max[j][i]=max(st_max[j][i-1],st_max[j+(1<<i-1)][i-1]);
            st_min[j][i]=min(st_min[j][i-1],st_min[j+(1<<i-1)][i-1]);
        }
    }
    sort(vc.begin(),vc.end());
    reverse(vc.begin(),vc.end());
    set <int> st;st.insert(0); st.insert(n+1);
    pre[n+1]=0; nxt[0]=n+1;
    pre[0]=0; nxt[n+1]=n+1;
    int N=n+1;
    for (auto x:vc){
        int val=x.first,id=x.second;
        st.insert(id);
        auto it=st.find(id);
        auto itp=prev(it),itn=next(it);
        auto p=(*itp),n=(*itn);
        pre[id]=p; nxt[id]=n;
        nxt[p]=id; pre[n]=id;
        tmp[0]=tmp2[0]=id;
        sum[0]=0; sum2[0]=0;
        for (int i=1; i<=k+1; i++){
            tmp[i]=pre[tmp[i-1]];
            sum[i]=sum[i-1]+b[tmp[i]];
            tmp2[i]=nxt[tmp2[i-1]];
            sum2[i]=sum2[i-1]+b[tmp2[i]];
        }
        for (int i=0; i<=k; i++){
            if (tmp[i]!=0&&tmp2[k-i]!=N){
                ans=max(ans,ask(tmp[i+1]+1,tmp[i],tmp2[k-i],tmp2[k-i+1]-1)-sum[i]-sum2[k-i]);
                //cout<<"--"<<tmp[i]<<" "<<tmp2[k-i]<<" "<<id<<" "<<i<<" "<<ask(tmp[i+1]+1,tmp[i],tmp2[k-i],tmp2[k-i+1]-1)-sum[i]-sum2[k-i]<<"\n";
            }
        }
    }
    cout<<ans;
}
```
:::
