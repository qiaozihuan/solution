# P3472 MAF-Mafia
## 题意
有 $n$ 个黑帮老大，对于第 $i$ 个黑帮老大，他在初始时刻用手枪瞄准了一个黑帮老大 $s_i$（$s_i$ 可以是 $i$）。然后他们按某种顺序开枪，且任意时刻只有一个人开枪。求在所有的开枪顺序中，最少和最多的死亡人数。
## 思路
### 方法
题目标签中给出了两种做法：贪心和 tarjan。而我由于觉得贪心比较简单，所以我使用的是贪心。
### 正解
由于顺序不定，所以谁死了都对其他人有影响。但没有被人用枪指着的人的目标是必死的，因为没有人会杀死他而让他的目标存活。由于我们要求的就是死的最多和最小的人数，那么我们可以求出最大和最小存活人数，最后用 $n$ 减最大和最小存活人数就可以得出最小和最大死亡人数了。
#### 输入并存储和处理普通树
我们可以用队列存储那些入度为 $0$ 的人，每次取出队首，先判断队首的目标是否死亡，如果他已经死了就跳过，如果他没死就把他标记为已死，并让他的目标入度减 $1$ 且标记为没死。如果他的目标入度为 $0$ 了，就将最大存活人数加 $1$ 并将他的目标入队。
#### 处理环和输出
环里的最大和最小存活人数很容易得出：最大存活环中的一半人，最小存活 $1$ 个人。而我们在扫描环的时候，要记录环的长度以及环中是否有入度为 $0$ 的人。如果环的长度 $>1$（如果环的长度 $=1$ 说明这是一个自环）且没有人入度为 0，则最小存活人数加 $1$，最大存活人数固定加环的长度 $\div 2$。最后输出 $n-mx$ 和 $n-mn$ 就可以了。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
int n;
int mx,mn;
int s[1000001];
int rd[1000001];
int die[1000001];
int not_die[1000001];
queue<int> q;
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    for (int i=1;i<=n;i++){
        cin>>s[i];
        rd[s[i]]++;
    }
    for (int i=1;i<=n;i++){
        if (rd[i]==0){
            mn++;
            mx++;
            die[i]=1;
            q.push(i);
        }
    }
    while (!q.empty()){
        int f=q.front();
        q.pop();
        if (die[s[f]]==1) continue;
        die[s[f]]=1;
        int no_die=s[s[f]];
        rd[no_die]--;
        not_die[no_die]=1;
        if (rd[no_die]==0){
            mx++;
            q.push(no_die);
        }
    }
    for (int i=1;i<=n;i++){
        int len=0;
        int fg=0;
        if (die[i]==0){
            for (int j=i;die[j]==0;j=s[j]){
                len++;
                fg|=not_die[j];
                die[j]=1;
            }
        }
        if (fg==0&&len>1) mn++;
        mx+=len/2;
    }
    cout<<n-mx<<' '<<n-mn;
    return 0;
}
```
