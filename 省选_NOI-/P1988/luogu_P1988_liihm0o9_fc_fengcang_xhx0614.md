当你认认真真的读完题目，并误以为这个题目很简单。

不就是广度优先级搜索吗，从 $1$ 开始，每次搜索队首的 $10$ 倍和 $10$ 倍加 $1$ 两个数，直到它是 $N$ 的倍数，输出这个数除以 $N$ 就可以了。

于是你得到了类似这样的代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
long long n;
queue<long long>q;
int main(){
    cin>>n;
    q.push(1);
    while(q.size()){
        if(q.front()<0) continue;//超出数据范围，剪枝。
        if(q.front()%n==0){
            cout<<q.front()/n;
            return 0;
        }q.push(q.front()*10);
        q.push(q.front()*10+1);
        q.pop();
    }
}
```

你信心满满得提交上去得了 $64$ 分。

其实这道题要开高精度。

### 思路。

也许有人看不懂前面的代码，我在这解释一下。

乘 $10$ 就是在原数后加 $0$，乘 $10$ 加 $1$ 就是在数后加 $1$。

之所以不用深搜，是因为广搜天然就用来找最小值。

### 正确的。

高精度的话可以用字符串，再用一个结构体储存当前数除以 $N$ 的余数和商，并不用储存当前数，因为余数具有可加可减可乘性，且利用商和被除数的关系（指被除数加或乘几，商与余数做同样运算，若余数大于除数，则商增加余数除以除数的结果，向下取整，余数则对除数取余），结构体就这样。
```cpp
#include<bits/stdc++.h>
using namespace std;
struct s{
    int y;//记录余数。
    string x;//记录商。
};
int n;
queue<s>q;//广搜队列。
string mn_str;//答案。
int main(){
    cin>>n;
}
```
接下来，进入广搜阶段，按照上文括号中的性质，就不用储存当前数了，而商每次乘 $10$，就相当于在字符串末尾拼接数。

队首为余数 $1$ 而商为字符串 $0$。

为防止超时，进行剪枝，记录余数是否出现过。
```cpp
#include<bits/stdc++.h>
using namespace std;
struct s{
    int y;
    string x;
};
int n;
queue<s>q;
string mn_str;
bool v[100000]={};//剪枝数组。
int main(){
    cin>>n;
    if(n==1){
   	    cout<<1;
    	return 0;
    }//特判1。
    q.push({1,"0"});//入队。
    while(q.size()){
        s f=q.front();
        q.pop();//出队。
        if(f.y==0){//找到答案。
            mn_str=f.x;
            break;
        }if(!v[f.y*10%n]){//剪枝。
            q.push({f.y*10%n,f.x+to_string(f.y*10/n)});
            v[f.y*10%n]=1;
        }
    	if(!v[(f.y*10+1)%n]){
            q.push({(f.y*10+1)%n,f.x+to_string((f.y*10+1)/n)});
            v[(f.y*10+1)%n]=1;
        }
    }
}int t=0;
    while(t!=mn_str.size()-1&&mn_str[t]=='0') t++;
    for(;t<mn_str.size();t++) cout<<mn_str[t];//去前导零的输出。
```
