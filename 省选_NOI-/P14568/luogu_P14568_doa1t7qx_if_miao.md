题目的描述很容易联想到连续段 dp。但是常规的连续段 dp 限制基本在值域上，此题中限制出现在下标上。

于是把下标和值域互换，四个限制分别为：

- 比 $i$ 小的数在 $i$ 左边。
- 比 $i$ 小的数在 $i$ 右边。
- 比 $i$ 大的数在 $i$ 左边。
- 比 $i$ 大的数在 $i$ 右边。

对这四个限制计数。限制一和二相当于强制插在最左边和最右边。限制三和四意味着插完这个数后这个排列的最左端或最右端被固定下来。

记 $f_{i,j,0/1,0/1}$ 表示填了 $[1,i]$，形成了 $j$ 段，最左端是否固定，最右端是否固定。

剩下的部分就是经典的连续段 dp。

限制一要求最左端未被固定，限制二要求最右端未被固定，填完之后可以选择固不固定。

限制三可以填在最左边一段的左边（如果最左端未固定）以及左数一二段的中间（强制至少和最左段连一起），限制四同理。

corner case 可以看代码，应该不难理解。

记得滚动数组。

```cpp
#include <bits/stdc++.h>
#define lint __int128
#define int long long
#define fi first
#define se second
#define Il inline
#define vec vector
#define pb push_back
#define IT ::iterator
#define p_q priority_queue

using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int> pii;
typedef double db;
const int N=5e3,mod=998244353;
const db eps=1e-9,pi=acos(-1.0);

// bool P1;

int n,a[N+5],f[2][N+5][2][2],z=0;

// bool P2;

signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    // cout<<abs((&P1)-(&P2))/1024/1024;return 0;
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
    }
    if(a[1]<=1){
        f[1][1][0][0]=f[1][1][0][1]=f[1][1][1][0]=f[1][1][1][1]=1;
    }else if(a[1]==2){
        f[1][1][1][0]=f[1][1][1][1]=1;
    }else{
        f[1][1][0][1]=f[1][1][1][1]=1;
    }
    for(int i=2;i<=n;i++,z^=1){
        for(int j=1;j<=n;j++){
            f[z][j][0][0]=f[z][j][0][1]=f[z][j][1][0]=f[z][j][1][1]=0;
        }
        for(int j=1;j<=i;j++){
            if(!a[i]){
                for(int k=0;k<2;k++){
                    f[z][j][k][0]=(f[z^1][j][0][0]+f[z^1][j-1][0][0])%mod;
                    f[z][j][k][1]=(f[z^1][j][0][1]+f[z^1][j-1][0][1])%mod;
                }
            }else if(a[i]==1){
                for(int k=0;k<2;k++){
                    f[z][j][0][k]=(f[z^1][j][0][0]+f[z^1][j-1][0][0])%mod;
                    f[z][j][1][k]=(f[z^1][j][1][0]+f[z^1][j-1][1][0])%mod;
                }
            }else if(a[i]==2){
                for(int k=0;k<2;k++){
                    f[z][j][1][k]=(f[z^1][j-1][0][k]+f[z^1][j][0][k]+f[z^1][j][1][k]+f[z^1][j+1][1][k])%mod;
                }
                if(j==1){
                    f[z][j][1][1]=(f[z][j][1][1]-f[z^1][j][1][1]+mod+f[z^1][j][1][0])%mod;
                }
            }else{
                for(int k=0;k<2;k++){
                    f[z][j][k][1]=(f[z^1][j-1][k][0]+f[z^1][j][k][0]+f[z^1][j][k][1]+f[z^1][j+1][k][1])%mod;
                }
                if(j==1){
                    f[z][j][1][1]=(f[z][j][1][1]-f[z^1][j][1][1]+mod+f[z^1][j][0][1])%mod;
                }
            }
            // cout<<i<<' '<<j<<' '<<f[i][j][0][0]<<' '<<f[i][j][0][1]<<' '<<f[i][j][1][0]<<' '<<f[i][j][1][1]<<'\n';
        }
    }
    cout<<f[z^1][1][1][1];
    return 0;
}
```
