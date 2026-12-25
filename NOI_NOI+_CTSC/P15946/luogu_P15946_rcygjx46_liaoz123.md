首先四个方向先可以分成左右、上下独立考虑，然后考虑合并。

画一下图可以知道，每一个向右的半平面 $X_i$ 都应当和一个向左的半平面 $X_j$ 形成**匹配**，并且，并且有 $X_i\le X_j$。可以通过归纳证明去掉落单了的半平面不会更劣。

从而我们可以对这个问题进行费用流建模。从而对于左、右这个方向，代价关于匹配个数的函数是**凸**的。上、下同理。设两个方向的函数分别为 $A(x),B(x)$。

再往后尝试求 $A(0)\sim A(k)$ 似乎很困难，直接模拟这个费用流或许是可以做的，但我们有更为巧妙的办法。

我们实际上要求 $C(k)=\min_{i=0}^k\{A(i)+B(k-i)\}$，注意到这是两个凸函数的 $(\min,+)$ 卷积，也即闵可夫斯基和，求得的函数仍然具有凸性。从而我们可以对 $C$ 函数做 wqs 二分，去掉个数的限制，内层求解 $A,B$ 的时候我们也不需要对每个个数都求解答案了。

现在问题在于求解内层的最优的 $A(x)$，这是一个经典的反悔贪心。我们维护一个小根堆， 维护当前已经加入但未匹配的、向右的半平面的最小代价，同时维护一个大根堆，里面放入已经匹配了的、代价最大的向左的半平面，每次加入一个向左的半平面，我们可以尝试从小根堆里拿一个来跟他匹配，匹配后将他放入大根堆，或者尝试用他顶替掉之前的一个已匹配的向左的半平面，从大根堆里拿一个出来即可。这两种情况取较优者。

求解 $B(x)$ 方法相同。

时间复杂度 $O(n\log n\log V)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+5;
struct node{
    int op;ll x,w;
    bool operator <(const node a)const{
        return x==a.x?op>a.op:x<a.x;
    }
}A[N],B[N];
int n,m,ca,cb;
ll ansa,ansb;
int solve(node *a,ll &ans,int n,ll d){
    priority_queue<ll> g;ans=0;int c=0;
    priority_queue<ll,vector<ll>,greater<ll> > f;
    for(int i=1;i<=n;i++){
        if(a[i].op)f.push(a[i].w);
        else{
            ll A=2e18,B=2e18;
            if(f.size())A=f.top()+a[i].w+d;
            if(g.size())B=a[i].w-g.top();
            if(A<B){
                if(f.size()&&A<0)
                ans+=A,c++,f.pop(),g.push(a[i].w);
            }
            else{
                if(g.size()&&B<=0)
                ans+=B,g.pop(),g.push(a[i].w);
            }
        }
    }
    return c;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        int op,x,y,c;
        cin>>op>>x>>y>>c;
        if(op<=2)A[++ca]={op-1,x,c};
        else B[++cb]={op-3,y,c};
    }
    sort(A+1,A+ca+1);sort(B+1,B+cb+1);
    ll l=-1e13,r=0;
    if(solve(A,ansa,ca,l)+solve(B,ansb,cb,l)<m){cout<<"-1\n";return 0;}
    while(l<r){
        ll mid=(l+r>>1);
        if(solve(A,ansa,ca,mid)+solve(B,ansb,cb,mid)<=m)r=mid;
        else l=mid+1;
    }
    solve(A,ansa,ca,r),solve(B,ansb,cb,r);
    cout<<ansa+ansb-m*r<<'\n';
	return 0;
}
```
