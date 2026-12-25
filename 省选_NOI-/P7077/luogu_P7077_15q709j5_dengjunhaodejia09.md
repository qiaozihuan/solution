总结 csp-s2020，正好写篇题解，如果想看历年 csp 总结，可看我专栏。

发现每一个加法操作我们知道他要乘多少我们就可以算答案了，考虑怎么算出要乘多少。

首先可以拓扑排序算出调用一个点要乘多少，就是子结点要乘多少的乘积，拓扑排序可轻松算出。


```cpp
  for(int i=1;i<=m;i++){
        if(ru[i]==0){
            q.push(i);
        }
    }
    while(q.size()){
        int id=q.front();
        q.pop();
        for(int i=0;i<g[id].size();i++){
            int v=g[id][i];
            ru[v]--;
            if(ru[v]==0){
                q.push(v);
            }
            Ans_cheng_yuchuli[v]*=Ans_cheng_yuchuli[id];
            Ans_cheng_yuchuli[v]%=mod;
        }
    }
```
然后对于每个加法用它后面乘的与当前函数乘的进行更新，就是用后出现的函数的乘积与拓扑排序调用过程后面的乘积计算，拓扑排序，注意乘法有结合律就行了。

```cpp
for(int i=Q;i>=1;i--){
        Ans_cheng_daan[XX[i]]+=Cheng;
        Ans_cheng_daan[XX[i]]%=mod;
        Cheng*=Ans_cheng_yuchuli[XX[i]];
        Cheng%=mod;
    }
    for(int i=1;i<=n;i++){
        a[i]=a[i]*Cheng%mod;
    }
    for(int i=1;i<=m;i++){
        if(Ru[i]==0){
            q.push(i);
        }
    }
    while(q.size()){
        int id=q.front();
        q.pop();
        int CC=1;
        for(int i=vec[id].size()-1;i>=0;i--){
            int v=vec[id][i];
            Ru[v]--;
            if(Ru[v]==0){
                q.push(v);
            }
            Ans_cheng_daan[v]+=Ans_cheng_daan[id]*CC;
            Ans_cheng_daan[v]%=mod;
            CC*=Ans_cheng_yuchuli[v];
            CC%=mod;
        }
    }
```
最后用加法统计答案即可。

完整代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
int a[200005],n;
int read(){
    int ch=getchar(),f=1,x=0;
    for(;!isdigit(ch);ch=getchar())f=(ch=='-'?-1:1);
    for(;isdigit(ch);ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
    return x*f;
}
int Opt[200005],X[200005],Y[200005];
vector<int> vec[200005];
int Ans_cheng_daan[200005],ru[200005],Ru[200005],Ans_cheng_yuchuli[200005];
vector<int> g[200005];
int XX[200005];
signed main(){
    n=read();
    for(int i=1;i<=n;i++){
        a[i]=read();
    }
    int m=read();
    for(int i=1;i<=m;i++){
        Opt[i]=read();
        if(Opt[i]==1){
            X[i]=read();
            Y[i]=read();
            Ans_cheng_yuchuli[i]=1;
        }else if(Opt[i]==2){
            X[i]=read();
            Ans_cheng_yuchuli[i]=X[i];
        }else{
            X[i]=read();
            for(int j=1;j<=X[i];j++){
                int x=read();
                g[x].push_back(i);
                vec[i].push_back(x);
                ru[i]++;
                Ru[x]++;
            }
            Ans_cheng_yuchuli[i]=1;
        }
    }
    queue<int> q;
    for(int i=1;i<=m;i++){
        if(ru[i]==0){
            q.push(i);
        }
    }
    while(q.size()){
        int id=q.front();
        q.pop();
        for(int i=0;i<g[id].size();i++){
            int v=g[id][i];
            ru[v]--;
            if(ru[v]==0){
                q.push(v);
            }
            Ans_cheng_yuchuli[v]*=Ans_cheng_yuchuli[id];
            Ans_cheng_yuchuli[v]%=mod;
        }
    }
    int Q=read();
    int Cheng=1;
    for(int i=1;i<=Q;i++){
        XX[i]=read();
    }
    for(int i=Q;i>=1;i--){
        Ans_cheng_daan[XX[i]]+=Cheng;
        Ans_cheng_daan[XX[i]]%=mod;
        Cheng*=Ans_cheng_yuchuli[XX[i]];
        Cheng%=mod;
    }
    for(int i=1;i<=n;i++){
        a[i]=a[i]*Cheng%mod;
    }
    for(int i=1;i<=m;i++){
        if(Ru[i]==0){
            q.push(i);
        }
    }
    while(q.size()){
        int id=q.front();
        q.pop();
        int CC=1;
        for(int i=vec[id].size()-1;i>=0;i--){
            int v=vec[id][i];
            Ru[v]--;
            if(Ru[v]==0){
                q.push(v);
            }
            Ans_cheng_daan[v]+=Ans_cheng_daan[id]*CC;
            Ans_cheng_daan[v]%=mod;
            CC*=Ans_cheng_yuchuli[v];
            CC%=mod;
        }
    }
    for(int i=1;i<=m;i++){
        if(Ru[i]==0 && Opt[i]==1){
            a[X[i]]+=Ans_cheng_daan[i]*Y[i]%mod;
            a[X[i]]%=mod;
        }
    }
    for(int i=1;i<=n;i++){
        cout<<a[i]<<' ';
    }
    return 0;
}
```
