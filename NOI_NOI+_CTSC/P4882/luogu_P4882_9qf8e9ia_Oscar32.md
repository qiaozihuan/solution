看到数据范围和一堆数字条件，很容易想到是数位 DP。

用 $dp_{i,cnt,a,b,c,\mathit{now}}$ 表示在前 $i$ 位，一共有 $cnt$ 个 $9$ 或 $6$，当前选的数字为 $a$，第 $i-1$ 位的数字为 $b$，第 $i-2$ 位的数字为 $c$，当前是否已经满足第三个条件（$\mathit{now}\in\{0,1\}$）。

对于每个 $dp_{i,cnt,a,b,c,\mathit{now}}$，转移可以枚举第 $i-3$ 位的数字 $d$。并设 $t = cnt - (a==9) - (a==6)$，即前 $i-1$ 位中 $9$ 或 $6$ 的个数。

当 $i \le 2$ 时，$\mathit{now}$ 一定是 $0$，转移来自 $dp_{i-1,t,b,c,d,0}$。

当 $i>2$ 时，分两种情况：

1. $\mathit{now}=0$：若当前的 $a,b,c$ 满足第三个条件，则直接跳过；否则转移来自 $dp_{i-1,t,b,c,d,0}$。

2. $\mathit{now}=1$：若当前的 $a,b,c$ 满足第三个条件，则转移来自 $dp_{i-1,t,b,c,d,0}$ 和 $dp_{i-1,t,b,c,d,1}$；否则转移只来自 $dp_{i-1,t,b,c,d,1}$。

交上去发现 WA，因为 $n$ 的范围最大是 $50$，答案规模可达 $10^{50}$，因此需要使用高精度。

改完之后又出现 MLE，如果每个状态都用字符串存储大数，空间会爆炸，因此采用滚动数组结合压位高精度。

最后成功 AC。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n,m;
const int BASE=100000000;
struct Big{
    vector<int> s;
    Big(){}
    Big(long long x){
        if(!x) s.push_back(0);
        while(x){
            s.push_back(x%BASE);
            x/=BASE;
        }
    }
};
Big& operator+=(Big &a,Big &b){
    long long now=0;
    for(int i=0;i<a.s.size()||i<b.s.size()||now;i++){
        if(i<a.s.size()) now+=a.s[i];
        if(i<b.s.size()) now+=b.s[i];
        if(i<a.s.size()) a.s[i]=now%BASE;
        else a.s.push_back(now%BASE);
        now/=BASE;
    }
    return a;
}
Big dp[51][10][10][10][2],pre[51][10][10][10][2];
//dp[i][cnt][a][b][c][now]
//前i位,有cnt个9/6,当前这一位a,前一位b,再前一位c,是否已经满足了最后的条件
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    for(int i=0;i<=9;i++){
        pre[(i==9)+(i==6)][i][0][0][0].s.push_back(1);
    }
    for(int i=2;i<=n;i++){
        for(int cnt=0;cnt<=i;cnt++){
            for(int a=0;a<=9;a++){
                for(int b=0;b<=9;b++){
                    for(int c=0;c<=9;c++){
                        for(int now=0;now<=1;now++){
                            dp[cnt][a][b][c][now].s.clear();
                        }
                    }
                }
            }
        }
        for(int cnt=0;cnt<=i;cnt++){
            for(int a=0;a<=9;a++){
                for(int b=0;b<=9;b++){
                    for(int c=0;c<=9;c++){
                        for(int now=0;now<=1;now++){
                            dp[cnt][a][b][c][now].s.push_back(0);
                            int all=(a==6)+(a==9)+(b==6)+(b==9)+(c==6)+(c==9);
                            if(cnt<all) continue;
                            if(i<=2){
                                if(now) continue;
                                if(c || !b) continue;
                                for(int d=0;d<=9;d++){
                                    dp[cnt][a][b][c][now]+=pre[cnt-(a==6)-(a==9)][b][c][d][0];
                                }
                            }
                            else{
                                if(i==3 && !c) continue;
                                int val=(a+b+c==9)+(a+b+c==6);
                                if(a) val|=((c*c+b*b)%a==9 || (c*c+b*b)%a==6);
                                if(now<val) continue;
                                if(val){
                                    for(int d=0;d<=9;d++){
                                        dp[cnt][a][b][c][now]+=pre[cnt-(a==6)-(a==9)][b][c][d][0];
                                        dp[cnt][a][b][c][now]+=pre[cnt-(a==6)-(a==9)][b][c][d][1];
                                    }
                                }
                                else{
                                    if(!now){
                                        for(int d=0;d<=9;d++){
                                            dp[cnt][a][b][c][now]+=pre[cnt-(a==6)-(a==9)][b][c][d][0];
                                        }
                                    }
                                    else{
                                        for(int d=0;d<=9;d++){
                                            dp[cnt][a][b][c][now]+=pre[cnt-(a==6)-(a==9)][b][c][d][1];
                                        }
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
        for(int cnt=0;cnt<=i;cnt++){
            for(int a=0;a<=9;a++){
                for(int b=0;b<=9;b++){
                    for(int c=0;c<=9;c++){
                        for(int now=0;now<=1;now++){
                            pre[cnt][a][b][c][now]=dp[cnt][a][b][c][now];
                        }
                    }
                }
            }
        }
    }
    Big ans;
    ans.s.push_back(0);
    for(int cnt=m;cnt<=n;cnt++){
        for(int a=0;a<=9;a++){
            for(int b=0;b<=9;b++){
                for(int c=0;c<=9;c++){
                    ans+=dp[cnt][a][b][c][1];
                }
            }
        }
    }
    vector <int> v=ans.s;
    reverse(v.begin(),v.end());
    cout<<v[0];
    for(int i=1;i<v.size();i++){
        int tmp=v[i];
        if(!tmp){
            for(int j=1;j<=8;j++) cout<<0;
            continue;
        }
        string s="";
        while(tmp){
            s+=char(tmp%10+48);
            tmp/=10;
        }
        reverse(s.begin(),s.end());
        while(s.size()<=7){
            s="0"+s;
        }
        cout<<s;
    }
    return 0;
}
```
