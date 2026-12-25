# P1988 火炬

## 思路

本题的核心是找到最小的正整数 $M$，使得 $N \times M$ 的十进制表示只含 $0$ 和 $1$。

等价于找到最小的只含 $0$ 和 $1$ 的正整数 $X$，使得 $X$ 能被 $N$ 整除，然后输出 $M = \frac{X}{N}$。

## 解法说明

我们可以按位数递增的顺序生成所有合法的 $X$。

由于BFS天然按层扩展，第一个到达余数 $0$ 的 $X$ 一定是所有可行解中位数最少的。

### 注意到
当我们追加一位数字时，新的余数完全由旧余数和追加位决定，即当追加位为 $d$ 时，$r_{new} = (r \times 10+d) \bmod N$。所以我们不需要存储完整的 $X$。

我们可以将每个余数作为一个节点，从起始余数 $1 \bmod N$ 出发，分别向 $(r \times 10+0) \bmod N$ 和 $(r \times 10+1) \bmod N$ 转移。

### 记录
为了最后能回溯出完整的 $X$，我们需要记录路径  $pre$，以及追加数字 $bit$。当 BFS 到达余数 $0$ 时，说明我们找到了一个 $X$ 能被 $N$ 整除。

### 回溯
从余数 $0$ 开始，沿着 $pre$ 链回溯到起始余数 $start$，沿途记录每一位 $bit$。因为回溯方向是从最低位到最高位，所以需要在末尾补上最高位 $start$，然后整体反转，得到正确的字符串。

### 计算 $M$
$N$ 很小，所以用高精度除以单精度除法就可以。

## 复杂度
**整体时间、空间复杂度均为 $O(N)$。**

**附上 AC 代码：**
```cpp
#include<bits/stdc++.h>
using namespace std;
// 高精度除以单精度，返回商 
string div(const string& big,int divisor){
    if(divisor==1) return big;
    string res;
    long long rem=0;
    for(char ch:big){
        rem=rem*10+(ch-'0');
        res.push_back('0'+rem/divisor);
        rem%=divisor;
    }
    // 去前导零 
    size_t p=res.find_first_not_of('0');
    if(p==string::npos) return "0";
    return res.substr(p);
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    int N;
    cin>>N;
    // 特判 
    if(N ==1){
        cout<<1<<endl;
        return 0;
    }
    // BFS 按余数搜索最小的只含 0/1 的倍数 X
    vector<int>pre(N,-1),bit(N,-1);
    queue<int> q;
    int start=1%N;
    pre[start]=-2;
    bit[start]=1;
    q.push(start);
    bool found=false;
    while(!q.empty()){
        int r=q.front();q.pop();
        for(int d=0;d<=1;++d){
            int nr=(r*10+d)%N;
            if(pre[nr]==-1){
                pre[nr]=r;
                bit[nr]=d;
                if(nr==0){
                    found=true;
                    break;
                }
                q.push(nr);
            }
        }
        if(found) break;
    }
    if(!found){
        cout<<"No Solution"<<endl;
        return 0;
    }
    //回溯构造 X 的字符串
    string Xstr;
    int cur=0;
    while(cur!=start){
        Xstr.push_back('0'+bit[cur]);
        cur=pre[cur];
    }
    Xstr.push_back('1');
    reverse(Xstr.begin(),Xstr.end());
    string Mstr=div(Xstr,N);
    cout<<Mstr<<endl;
    return 0;
}
```
感谢阅读·(*╹▽╹*)·
