你说得对，真就是按照部分分提示打表找规律就行。

::::info[打表代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
int T,n,answ;
vector<int> ans;
void solve(){
    cin>>n,answ=1e9,ans.clear();
    for(int s=0;s<(1<<n);++s){
        int c0=0,c1=0;
        for(int i=0;i<n;++i){
            int t=0;
            for(int j=i;j<n;++j){
                t+=((s>>j&1)?-1:1);
                if(t>=0)++c0;
                else ++c1;
            }
        }if(max(c0,c1)<answ)
            ans.clear(),ans.push_back(s),
            answ=max(c0,c1);
        else if(max(c0,c1)==answ)
            ans.push_back(s);
    }cout<<answ<<' '<<(n*(n+1)+3)/4<<'\n';
    for(int anss:ans)for(int i=0;i<n;++i)
        cout<<(anss>>i&1)<<(i==n-1?'\n':' ');
}signed main(){
    freopen("a.in","r",stdin);
    freopen("a.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    for(cin>>T;T;--T)solve();
    return 0;
}
```
::::

发现 $n\ge 8$ 时满足下界 $\lceil\frac{n(n+1)}{4}\rceil$，特别地，所有 $n$ 为偶数都能到达下界。

### subtask 5

直接看样例

```
2
0 1
5
0 1 1 0
11
0 1 0 1 1 0
18
0 1 0 1 1 0 1 0
```

相当于前后轮流添加 `01` 和 `10` 就行。

### subtask 6

$n=1$ 的情况显然是蛆，直接 $n=9$ 和 $n=17$，我们希望从中找到一点有规律的。

刚好，按照的打表代码看每组最后一行，也就是从右往左字典序最大的那个。

```
0 0 1 0 0 1 1 1 1 
0 0 0 0 0 1 0 0 0 1 1 1 1 1 1 1 1 
```

遂猜测依次为 $3k+2$ 个 `0`，$1$ 个 `1`，$k+2$ 个 `0`，$\lfloor\frac n2\rfloor$ 个 `1`，其中 $k=\lfloor\frac n8\rfloor-1$。

交上去对了，那意味着其它三种本质相同。

### subtask 7

看 $n=11$ 和 $n=19$。

```
0 0 0 1 0 0 1 1 1 1 1
0 0 0 0 0 0 1 0 0 0 1 1 1 1 1 1 1 1 1
```

得出 $3k+3$ 个 `0`，$1$ 个 `1`，$k+2$ 个 `0`，$\lfloor\frac n2\rfloor$ 个 `1`。

### subtask 8

看 $n=13$ 和 $n=21$。

```
0 0 0 0 1 0 0 1 1 1 1 1 1
0 0 0 0 0 0 0 1 0 0 0 1 1 1 1 1 1 1 1 1 1
```

得出 $3k+4$ 个 `0`，$1$ 个 `1`，$k+2$ 个 `0`，$\lfloor\frac n2\rfloor$ 个 `1`。

### subtask 9

你以为会是 $3k+5$ 个 `0` 起手吗？不是。

看 $n=15$ 和 $n=23$，已经是打表的极限了。

```
1 0 0 1 0 0 0 0 1 1 1 1 1 1 1
1 0 0 0 0 0 1 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1 1
```

但是依旧按照之前的思想，可以得出 $1$ 个 `1`，$3k+2$ 个 `0`，$1$ 个 `1`，$k+4$ 个 `0`，$\lfloor\frac n2\rfloor$ 个 `1`。

### 正解

把 $n=1,3,5,7$ 按照样例特判一下就行，其余就是拼拼乐。

```cpp
#include<bits/stdc++.h>
#define F(a) for(int i=1;i<=(a);++i)
using namespace std;
int T,n,t;
void solve(){
    cin>>n,t=n/8-1;
    if(n==1){cout<<"1\n0\n";return;}
    if(n==3){cout<<"3\n1 0 1\n";return;}
    if(n==5){cout<<"8\n0 1 0 1 1\n";return;}
    if(n==7){cout<<"15\n1 1 0 0 1 1 0\n";return;}
    cout<<(1ll*n*(n+1)+3)/4<<'\n';
    if(n%2==0){
        F((n+3)/4)cout<<"0 1 ";
        F(n/4)cout<<"1 0 ";
        cout<<'\n';
    }else if(n%8==1){
        F(t*3+2)cout<<"0 ";
        cout<<"1 ";
        F(t*1+2)cout<<"0 ";
        F(n/2)cout<<"1 ";
        cout<<'\n';
    }else if(n%8==3){
        F(t*3+3)cout<<"0 ";
        cout<<"1 ";
        F(t*1+2)cout<<"0 ";
        F(n/2)cout<<"1 ";
        cout<<'\n';
    }else if(n%8==5){
        F(t*3+4)cout<<"0 ";
        cout<<"1 ";
        F(t*1+2)cout<<"0 ";
        F(n/2)cout<<"1 ";
        cout<<'\n';
    }else if(n%8==7){
        cout<<"1 ";
        F(t*3+2)cout<<"0 ";
        cout<<"1 ";
        F(t*1+4)cout<<"0 ";
        F(n/2)cout<<"1 ";
        cout<<'\n';
    }
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    for(cin>>T;T;--T)solve();
    return 0;
}
```
