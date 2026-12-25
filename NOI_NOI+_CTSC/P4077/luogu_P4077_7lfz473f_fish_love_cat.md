啥玩意这为啥有紫啊。~~我是 pdl 我认为这个玩意和【模板】nim 游戏一个难度，建议降绿。~~

----

经典考虑把反转看成加点。显然如果一个位置上有两个点那么对称操作等于没点。

于是每个点都是独立的问题。

子局面很少所以暴力模拟题意算 $\text{SG}$ 值即可。

一个子局面新加入的点看成一组独立的游戏，那么这个子局面的 $\text{SG}$ 值就是新加入的点的 $\text{SG}$ 值的异或和。

所有子局面的 $\text{SG}$ 值的 $\text{mex}$ 就是当前点的 $\text{SG}$ 值。

一个点只会影响其左侧的点，从左到右递推的计算 $\text{SG}$ 值即可。

这个暴力枚举子局面可以有多暴力呢？时间复杂度 $O(\frac{n^2}\omega+n\log^3 n)$ 过了。

```cpp
#include<bits/stdc++.h>
using namespace std;
bitset<10005>st;
void init_st(){
    st.set();
}
void add(int x){
    st[x]=0;
}
int mex(){
    return st._Find_first();
}
int sg[30005];
int qpow(int a,int b){
    int ans=1;
    while(b){
        if(b&1)ans=ans*a;
        a=a*a;
        b>>=1;
    }
    return ans;
}
void solve(){
    int n,mq;
    cin>>n>>mq;
    int ans=0;
    for(int i=1;i<=n;i++){
        init_st();
        int x=i;
        int a=0,b=0;
        while(x%2==0){
            x/=2;
            a++;
        }
        while(x%3==0){
            x/=3;
            b++;
        }
        sg[i]=0;
        for(int q=1;q<=mq;q++)
        for(int p=1;p*q<=b;p++){
            int flc=0;
            for(int j=0;j<=q;j++)
            flc^=sg[x*qpow(2,a)*qpow(3,b-p*j)];
            add(flc);
        }
        for(int q=1;q<=mq;q++)
        for(int p=1;p*q<=a;p++){
            int flc=0;
            for(int j=0;j<=q;j++)
            flc^=sg[x*qpow(2,a-p*j)*qpow(3,b)];
            add(flc);
        }
        sg[i]=mex();
        int qwq;
        cin>>qwq;
        if(qwq==0)ans^=sg[i];
    }
    if(ans)cout<<"win\n";
    else cout<<"lose\n";
}
int main(){
    int t;
    cin>>t;
    while(t--)solve();
    return 0;
}
// 我已经为我的罪行真心悔过
// 用这一曲挽歌埋葬我的罪恶
```
