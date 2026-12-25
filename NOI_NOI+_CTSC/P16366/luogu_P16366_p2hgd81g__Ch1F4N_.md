不妨先枚举 $k$。

抽象一下题意，每个 $t_i$ 有个取值区间 $[L_i,R_i]$，要求在 $t_i$ 不降的前提下最大化 $\sum_{i=1}^k a_i+b_it_i$。

考虑**直接贪**，具体而言如果 $b_i < 0$ 我们就希望直接取 $L_i$，否则若 $b_i \geq 0$ 就希望取 $R_i$，按照这个方法从前往后贪心发现可以满足大部分情况（先让 $L_i$ 取前缀 $\max$，$R_i$ 取后缀 $\min$），除了一种情况：$b_i \geq 0$ 且 $b_{i+1} < 0$ 而且 $R_i > L_{i+1}$。

考虑**转换到普通的情况**，注意到此时可以通过调整证明一定存在最优解满足 $t_i=t_{i+1}$，因此我们直接合并这两个人（$b_i$ 相加 $[L_i,R_i]$ 取交）即可。

可以使用栈 $O(n)$ 地维护这个过程，同时注意到这个过程中我们可以对于所有长度大于 $\max p_i$ 的前缀求答案（因为 $R_i$ 的限制在 $\max p_i$ 之后就只跟下标有关了），那么枚举 $k$ 的过程就省掉了，时间复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn = 1e6+114;
int a[maxn],b[maxn];
int L[maxn],R[maxn];
int n;
int mink;
stack< array<int,3> > st;//(l,r,b)
int sum;
int ans=-1e18;
void Ins(int l,int r,int B){
    if(st.size()==0){
        st.push({l,r,B});
        if(B>=0) sum+=B*r;
        else sum+=B*l;
    }else{
        if(B>=0){
            st.push({l,r,B});
            sum+=B*r;
        }else{
            if(st.top()[2]<0){
                //上一个取的也是 L，那么肯定不超过这个 L
                st.push({l,r,B});
                sum+=B*l;
            }else{
                if(st.top()[1]<=l){
                    st.push({l,r,B});
                    sum+=B*l;
                }else{
                    int lstl=st.top()[0],lstr=st.top()[1],lstb=st.top()[2];
                    st.pop();
                    l=max(l,lstl);
                    r=min(r,lstr);
                    B+=lstb;
                    if(lstb>=0) sum-=lstb*lstr;
                    else sum-=lstb*lstl;
                    Ins(l,r,B);
                }
            }
        }
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i]>>b[i];
        L[i]=0;
        R[i]=i-1;
    }
    for(int i=1;i<=n;i++){
        int p;
        cin>>p;
        if(p!=-1){
            mink=max(mink,p);
            R[p]=min(R[p],i-1);
            L[p+1]=max(L[p+1],i);
        }   
    }
    for(int i=2;i<=n;i++) L[i]=max(L[i],L[i-1]);
    for(int i=n-1;i>=1;i--){
        R[i]=min(R[i],R[i+1]);
    }
    if(mink==0) ans=max(ans,sum);
    for(int i=1;i<=n;i++){
        if(L[i]>R[i]) break;
        //加入 i
        sum+=a[i];
        Ins(L[i],R[i],b[i]);
        //cerr<<i<<" "<<sum<<"\n";
        if(i>=mink) ans=max(ans,sum);
    }
    cout<<ans<<"\n";
    return 0;
}
```
