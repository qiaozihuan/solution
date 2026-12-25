### 前言
看到只有一个题解 还是 Astra 吓哭了/ll。
### 做法
首先看到数据范围 大概是 $O(n \log n)$ 级别的东西
容易观察出来 $1 \sim n$ 和 $n+1\sim 2n$ 之间的关联只有 $i \to i+n$，$2n \to 1$  和 $n \to n+1$ 这几条边。
考虑如下构造。
![](https://cdn.luogu.com.cn/upload/image_hosting/35zmb98d.webp)
在不考虑红边的情况下 可以整出 `dp` 方程 $dp_{i,0/1,0/1}$ 表示：在第 $i$ 位 $a_i$ 选或不选 $i+n$ 选或不选的最大匹配数量与方案数。
转移方程太复杂了，就不放了。（可以看后面代码）
然后考虑红边，发现它们组合后只有 4 种 直接考虑暴力在 dp 前处理，大概代码如下
```cpp
if(a[1]=='o'&&a[2*n]=='o'){
	a[1]=a[2*n]='x';
	get_ans();
	a[1]=a[2*n]='o';
}
```
然后就做完了 整体时间复杂度为：$O(n)$。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
const int mod=998244353;
using namespace std;
const int N=2e6+5;
struct node{
    int x,y;
    node operator+(const node a) const{
        if(a.x==x){
            return {a.x,(a.y+y)%mod};
        }
        return (a.x>x)?a:(node){x,y};
    }
    node& operator+=(const node& a) {
        *this = *this + a;
        return *this;
    }
}dp[N][2][2];
int n;
char a[N];
void get_ans(){
    dp[0][0][0]={0,1};
    for(int i=1;i<=n;i++){
        dp[i][0][0]=dp[i][0][1]=dp[i][1][0]=dp[i][1][1]=(node){(int)-1e9,0};
    }
    for(int i=1;i<=n;i++){
        if(a[i]==a[i+n]&&a[i]=='o'){
            node tmp=(dp[i-1][1][0]+dp[i-1][1][1]+dp[i-1][0][0]+dp[i-1][0][1]);
            tmp.x++;
            dp[i][1][1]+=tmp;
        }
        node tmp=(dp[i-1][1][0]+dp[i-1][1][1]+dp[i-1][0][0]+dp[i-1][0][1]);
        // tmp.x++;
        dp[i][0][0]+=tmp;
        if(i==1)continue;
        if(a[i]=='o'&&a[i-1]=='o'){
            node tmp=(dp[i-1][0][0]+dp[i-1][0][1]);
            tmp.x++;
            dp[i][1][0]+=tmp;
        }
        if(a[i+n]=='o'&&a[i-1+n]=='o'){
            node tmp=(dp[i-1][0][0]+dp[i-1][1][0]);
            tmp.x++;
            dp[i][0][1]+=tmp;
        }
        if(a[i+n]=='o'&&a[i-1+n]=='o'&&a[i]=='o'&&a[i-1]=='o'){
            node tmp=(dp[i-1][0][0]);
            tmp.x+=2;
            dp[i][1][1]+=tmp;
        }
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin >> n;
    for(int i=1;i<=n*2;i++){
        cin >> a[i];
    }
    if(n==1&&a[1]=='o'&&a[2]=='o'){
        cout << "1 1";
        return 0;
    }
    node ans={-1,0};
    if(a[1]=='o'&&a[2*n]=='o'){
        a[1]=a[2*n]='x';
        get_ans();
        ans+=(node){dp[n][0][0].x+1,dp[n][0][0].y};
        ans+=(node){dp[n][1][0].x+1,dp[n][1][0].y};
        ans+=(node){dp[n][0][1].x+1,dp[n][0][1].y};
        ans+=(node){dp[n][1][1].x+1,dp[n][1][1].y};
        if(a[n]=='o'&&a[n+1]=='o'){
            a[n]=a[n+1]='x';
            get_ans();
            ans+=(node){dp[n][0][0].x+2,dp[n][0][0].y};
            ans+=(node){dp[n][1][0].x+2,dp[n][1][0].y};
            ans+=(node){dp[n][0][1].x+2,dp[n][0][1].y};
            ans+=(node){dp[n][1][1].x+2,dp[n][1][1].y};
            a[n]=a[n+1]='o';
        }
        a[1]=a[2*n]='o';
    }
    if(a[n]=='o'&&a[n+1]=='o'){
        a[n]=a[n+1]='x';
        get_ans();
        ans+=(node){dp[n][0][0].x+1,dp[n][0][0].y};
        ans+=(node){dp[n][1][0].x+1,dp[n][1][0].y};
        ans+=(node){dp[n][0][1].x+1,dp[n][0][1].y};
        ans+=(node){dp[n][1][1].x+1,dp[n][1][1].y};
        a[n]=a[n+1]='o';
    }
    get_ans();
    ans+=(node){dp[n][0][0].x,dp[n][0][0].y};
    ans+=(node){dp[n][1][0].x,dp[n][1][0].y};
    ans+=(node){dp[n][0][1].x,dp[n][0][1].y};
    ans+=(node){dp[n][1][1].x,dp[n][1][1].y};
    // ans+=(node){1,0};
    cout << ans.x << ' ' << ans.y << '\n';
    return 0;
}
```
