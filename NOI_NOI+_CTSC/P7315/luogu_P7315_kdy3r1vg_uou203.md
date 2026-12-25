若只使用操作 $1,2$ 即可达成目标，必存在 $C$ 使得每一行要么与 $C$ 完全相同，要么与 $C$ 完全相反。

于是，题目可以转化为：可以最多修改 $K$ 格，问能否达成以上状态。

对于选定的 $C$，设第 $i$ 行与 $C$ 有 $d_i$ 格不同，则修改的总格子数为

$$s=\sum \min(d_i,n-d_i)$$

### 当 $k<n$ 时

由抽屉原理，可得 $n$ 行中必有一行的修改次数为 $0$。

枚举这一行，检查 $s$ 是否 $\le k$ 即可。

### 当 $k=n$ 时

除了有一行修改次数为 $0$ 的情况以外，还有每一行都恰好修改 $1$ 格的情况。

在第 $1$ 行中枚举被修改的格子，检查 $s$ 是否 $\le k$ 即可。

时间复杂度为 $O(\frac{n^3}{w})$，其中 $w$ 为 bitset 优化的常数。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int N=1005;
int n,k;
bitset<N> a[N];

bool check(bitset<N> b){
    int res=0;
    for(int i=1;i<=n;i++){
        int d=(a[i]^b).count();
        res+=min(d,n-d);
        if(res>k) return false;
    }
    return true;
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);

    cin >> n >> k;
    for(int i=1;i<=n;i++){
        string s;
        cin >> s;
        for(int j=0;j<n;j++)
            if(s[j]=='o')
                a[i][j+1]=1;
    }

    for(int i=1;i<=n;i++)
        if(check(a[i])){
            cout << "DA\n";
            return 0;
        }
        
    if(k==n){
        for(int j=1;j<=n;j++){
            a[1].flip(j);
            if(check(a[1])){
                cout << "DA\n";
                return 0;
            }
            a[1].flip(j);
        }
    }

    cout << "NE\n";
    return 0;
}
```
