好神秘的题目。

先给每一个字符串赋一个随机权值 $a_i$，并且记录 $sum_{i,j}$ 表示所有第 $i$ 个字符为 $j$ 的字符串的权值和。

接着枚举每个字符串看看是不是模式串。如果这个字符串和第 $j$ 个字符串有 $k$ 位不同，则产生 $a_j \times k$ 的贡献。

如果它和全部字符串都有 $k$ 个不同，则应该产生 $\sum_{j\neq i} a_j \times k$ 的贡献，直接判断就好了。

:::success[代码]
```cpp
#include <iostream>
#include <ctime>
#include <random>
using namespace std;

int n,m,k;
string s[4110];
mt19937 gen(time(0));
int a[4110];
int sum[4110][4];
int sumn=0;

int zzr(char ch){
    if(ch=='A'){
        return 0;
    }else if(ch=='C'){
        return 1;
    }else if(ch=='G'){
        return 2;
    }else{
        return 3;
    }
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m>>k;
    for(int i=1;i<=n;i++){
        cin>>s[i];
        a[i]=gen();
        sumn+=a[i];
        for(int j=0;j<m;j++){
            sum[j][zzr(s[i][j])]+=a[i];
        }
    }
    for(int i=1;i<=n;i++){
        int sumi=0;
        for(int j=0;j<m;j++){
            sumi+=sum[j][0]+sum[j][1]+sum[j][2]+sum[j][3]-sum[j][zzr(s[i][j])];
        }
        if(sumi==(sumn-a[i])*k){
            cout<<i;
            return 0;
        }
    }
    return 0;
}
```
:::
