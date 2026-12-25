考虑字典序的定义：在一个字前缀相同的情况下，如果后面有一个空，则空的小，否则后面小的小。

对应到原来上，那就是：如果后面可以是空，则尽量是空，否则使得下一个尽可能在前面。

异或操作启示线性基，也启示 bitset，考虑我们需要做啥：判断后侧能不能全是 $0$，考虑这一位能不能是 $1$。

后侧启示线性基代表后缀。

考虑对线性基进行如下处理使得前面的决策不会影响后面决策：从右向左边处理，对每个使得左边还没处理的线性基不存在这一位。

这样对于一个后缀我们能够判断是否存在情况使得后面全空：从右向左，直接对存在赋 $0$。这是独立的。

剩下的直接贪心处理即可，啥时候后面处理的和现在后面的一样了，直接后面全 $0$，退出即可。

时间复杂度 $O(\frac{nmq}{\omega})$。

```cpp
#include<bits/stdc++.h>
using namespace std;
bitset<2003>x[2003];
bitset<2003>w[2003];
bitset<2003>hp[2003];
bool ue[2003];
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int n,m,q;
    cin>>n>>m>>q;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            char c;
            cin>>c;
            x[i][j]=c-'0';
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(x[i][j]){
                if(ue[j]){
                    x[i]^=w[j];
                }else{
                    ue[j]=1;
                    w[j]=x[i];
                    break;
                }
            }
        }
    }
    for(int i=m;i>=1;i--)if(ue[i]){
        for(int j=i-1;j>=1;j--)if(ue[j]){
            if(w[j][i]){
                w[j]^=w[i];
            }
        }
    }
    while(q--){
        bitset<2003>inp;
        for(int i=1;i<=m;i++){
            char c;
            cin>>c;
            inp[i]=c-'0';
        }
        for(int i=m;i>=1;i--){
            hp[i]=hp[i+1];
            if(inp[i]&&ue[i]){
                hp[i]^=w[i];
            }
        }
        bitset<2003>nc=inp;
        bitset<2003>ma;
        for(int i=1;i<=m;i++)ma[i]=1;
        for(int i=0;i<=m;i++){
            if(i){
                if(nc[i]==0&&ue[i]){
                    nc^=w[i];
                }
            }
            if((nc&ma)==hp[i+1]){
                nc^=hp[i+1];
                break;
            }
            ma[i+1]=0;
        }
        for(int j=1;j<=m;j++){
            cout<<nc[j];
        }
        cout<<'\n';
    }
    return 0;
}
```
