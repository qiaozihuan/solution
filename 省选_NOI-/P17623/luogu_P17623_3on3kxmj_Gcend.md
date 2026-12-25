这个题我给的 Subtask 这么优美怎么没人写啊喂！

题解中写的做法大概不是最好写的，但是这是尽我所能最好描述的做法了。

~~其他合适的做法凭借我的语文能力疑似无法做到很好的描述。~~

## Subtask 1
搜索。

## Subtask 2、3

**注：此处 $...$ 表示的数与其前后的数相同，如果给出的构造比 $n$ 长，只取前 $n$ 位即可。**

分类讨论。
对于 $n \le 2$ 的部分可以特判，下面只讨论一般情况。  

- $k=0$，构造 $1 ,... ,1$。
- $k=1$，构造 $0,0,1,...,1$。
- $k=2$，
  - 若 $n$ 为奇数，构造 $0,1,0,1,...,1$。
  - 若 $n$ 为偶数，构造 $0,2,2,1,...,1$。
- $k=3$，
  - 若 $n$ 为奇数，构造 $0,2,1,...,1$。
  - 若 $n$ 为偶数，构造 $0,1,2,...,2$。

## Subtask 4
同上述 $k=0$ 的情况。

## Subtask 5

**注：此处 $...$ 表示的数与前后的数呈等差数列规律，故省略。**

构造一个只有两端为 $0$ 且对称的序列，
因为序列是对称的，所以只有对称的子序列会产生贡献，其它的会被抵消掉。
又因为只有两端有 $0$，所以只有整个区间会产生贡献。

最后的构造形如：$0,1,2,...,k-1,...,2,1,0$ 或 $0,1,2,...,k-1,k-1,...,2,1,0$。

如果这个不够长，可以在中间对称的添加 $0 \sim k-1$ 的数。

~写这个疑似可以过 Sub2、3。~
## Subtask 6
**注：此处 $...$ 表示的数与前后的数呈等差数列规律，故省略。**

- 若 $n$ 为奇数，构造序列 $0,n-1,n-2,n-3,...,1$。
- 若 $n$ 为偶数，构造序列 $0,1,2,n-1,n-2,...,3$。

## Subtask 7、8
**说明：下面所述做法在 $k \le 3$ 时会有问题，可以跟 Sub 3 拼起来。**

给出一种比较好理解的做法。

令 $ans_1=0$，$mx_i$ 表示前缀 $ans_1 \sim ans_i$ 的 $\text{mex}$，$P=2^a \le k$。
此时，若 $P>n$，则无解。

- $n$ 为偶数时，显然此时 $P \le n$，
  - $P<k$ 时，$mx_{P}=P,mx_{P-1}=P\oplus k$。
  - $P=k$ 时，$mx_P=P,mx_{P-1}=3,mx_{P-2}=2$。
  - $mx_{other \le P}=1$。
- $n$ 为奇数时，显然此时 $P+1 \le n$，
  - $P<k$ 时，$mx_{P+1}=P+1,mx_{P}=(P+1)\oplus k$。
  - $P=k$ 时，$mx_{P+1}=P+1,mx_P=3,mx_{P-1}=2$。
  - $mx_{other \le P+1}=1$。

于是，我们构造出了 $mx$ 序列，考虑还原。

彩蛋：这一部分是 [[省选联考 2026] 排列游戏](/problem/P15652) 的 $0$ 在第一位时的 corner case。

~~因为本人不想在此处重新写一遍证明，所以请在 [[省选联考 2026] 排列游戏](/problem/P15652) 处自行观看题解。~~

原理是 $mx_i < mx_{i+1}$ 时，$A_{i+1}=mx_i$。
> 因为 $mx_i$ 表示前缀区间中不包含 $mx_i$ 这个数。
> 而 $mx_{i+1}$ 表示前缀区间中包含 $mx_i$ 这个数。
> 那么就有 $A_{i+1}=mx_i$。

按照此方法还原，空位按顺序填没有填过的非负整数即可。

接下来考虑后面空缺的位置，全部都填 $n$ 即可抵消掉，那么这道题就愉快的做完了。

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n,k;
    cin >>n>>k;
    if(n==1&&k<2) cout <<n-k;
    else if(n==2&&k<4&&k!=2) cout <<(!k)<<" "<<(bool)(k-1);
    else if(n<=2) cout <<-1;
    else if(k==0) for(int i=1;i<=n;i++) cout <<"1 ";
    else if(k==1){
        cout <<"0 0 ";
        for(int i=3;i<=n;i++) cout <<"1 ";
    }
    else if(k==2){
        if(n&1){
            cout <<"0 1 0 ";
            for(int i=4;i<=n;i++) cout <<"1 ";
        }
        else {
            cout <<"0 2 2 ";
            for(int i=4;i<=n;i++) cout <<"1 ";
        }
    }
    else if(k==3){
        if(n&1){
            cout <<"0 2 1 ";
            for(int i=4;i<=n;i++) cout <<"1 ";
        }
        else {
            cout <<"0 1 2 ";
            for(int i=4;i<=n;i++) cout <<"2 ";
        }
    }
    else {
        int p=1;
        while((p<<1)<=k) p<<=1;
        if(p>n){
            cout <<-1;
            return 0;
        }
        cout <<"0 ";
        if(n&1){
            if(p<k){
                int q=k^p;
                for(int i=p;i>0;i--) if(i!=q) cout <<i<<" ";
                cout <<q<<" ";
            }
            else {
                for(int i=p;i>3;i--) cout <<i<<" ";
                cout <<"1 2 3 ";
            }
            for(int i=1;i<n-p;i++) cout <<n<<" ";
        }   
        else {
            if(p<k){
                int q=k^p;
                for(int i=p-1;i>0;i--) if(i!=q) cout <<i<<" ";
                cout <<q<<" ";
            }
            else {
                for(int i=p-1;i>3;i--) cout <<i<<" ";
                cout <<"1 2 3 ";
            }
            for(int i=1;i<=n-p;i++) cout <<n<<" ";
        }
    }
    return 0;
}
```
:::

---

此外，给出一份其他做法的代码。

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
vector<int> v;
const int N=1e7+10;
int n,t,a[N],st[N];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>t;
    if(n==1&&t<2) cout <<n-t;
    else if(n==2&&t<4&&t!=2) cout <<(!t)<<" "<<(bool)(t-1);
    else if(n<=2) cout <<-1;
    else {
        int p=1;
        while((p<<1)<=n) p<<=1;
        if(t>=(p<<1)){
            cout <<-1<<" ";
            exit(0);
        }    
        if(n&1) t^=(p+1);
        if(t==0){
            for(int i=1;i<=p;i++) v.push_back(1);
        }
        else if(t==1){
            for(int i=1;i<=p-2;i++) v.push_back(1);
            v.push_back(2),v.push_back(3);
        }
        else if(t==p){
            for(int i=1;i<=p-3;i++) v.push_back(1);
            v.push_back(2),v.push_back(3),v.push_back(p);
        }
        else if(t>p){
            for(int i=1;i<=p-2;i++) v.push_back(1);
            v.push_back(t^(p+1)^1),v.push_back(p);
        }
        else {
            for(int i=1;i<=p-1;i++) v.push_back(1);
            v.push_back(t^1);
        }
        if(n&1) v.push_back(p+1);
        int len=v.size(),cnt=0;
        a[0]=0,st[v[len-1]]=1;
        for(int i=0;i<len-1;i++) if(v[i]!=v[i+1]) a[i+1]=v[i],st[v[i]]=1;
        for(int i=0;i<len;i++){
            if(a[i]) continue;
            while(st[cnt]) cnt++;
            a[i]=cnt,st[cnt]=1;
        }
        for(int i=len;i<n;i++) a[i]=n;
        for(int i=n-1;i>=0;i--) cout <<a[i]<<" ";
    }
    return 0;
}
```
:::
