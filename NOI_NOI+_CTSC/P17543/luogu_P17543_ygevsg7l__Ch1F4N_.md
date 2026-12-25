**考虑增量**，我们尝试从修改前的序列的最优解法推出修改后的序列的最优解。

不妨先考虑在末尾加了两个 $w$ 的情况，观察性质注意到**最后一个 $w$ 总会是右括号**，不妨**先使得合法再考虑最大化**，那么让倒数第二个 $w$ 为左括号就肯定合法了，接下来考虑最大化贡献，**考虑反悔**，我们可能会把前面的某个右括号变成左括号并将倒数第二个从左括号变成右括号，**猜测这个反悔只会单步进行**，也就是我们只考虑形如这样的调整而不考虑更长的反悔链，感受一下会发现有道理，注意到这么反悔一定不会产生非法情况（因为总是可以保证前缀左括号不少于右括号且两种括号数量相同），所以用堆维护两种括号即可。

在开头加两个 $w$ 处理办法和上面类似。

那加开头结尾怎么办呢？**考虑转换为上面的情况**，我们处理两套结构，一套结构是原序列，一套结构是原序列除掉开头结尾，容易发现两套结构即可支持所有类型的操作，时间复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
struct DS{
    priority_queue<int,vector<int>,greater<int>> L,R;
    int ans;
    void InsH(int x,int y){
        ans+=x;
        if(L.size()>0&&y>L.top()){
            ans+=y-L.top();
            R.push(-L.top());
            L.pop();
            L.push(y);
        }else R.push(-y);
        L.push(x);
    }
    void InsT(int x,int y){
        if(R.size()>0&&-x>R.top()){
            ans+=-R.top();
            L.push(-R.top());
            R.pop();
            R.push(-x);
        }else L.push(x),ans+=x;
        R.push(-y);
    }
    void clear(){
        ans=0;
        while(L.size()>0) L.pop();
        while(R.size()>0) R.pop();
    }
}A,B;
int fr,bk;
int q;
void work(){
    fr=bk=0;
    A.clear();
    B.clear();
    cin>>q;
    for(int i=1;i<=q;i++){
        int op,x,y;
        cin>>op>>x>>y;        
        if(i==1){
            if(op==1) swap(x,y);
            A.InsH(x,y);
            fr=x,bk=y;
        }else{
            if(op==1){
                swap(x,y);
                A.InsH(x,y);
                B.InsH(y,fr);
                fr=x;
            }else if(op==2){
                swap(A,B);
                A.InsH(x,fr);
                A.InsT(bk,y);
                fr=x,bk=y;
            }else{
                A.InsT(x,y);
                B.InsT(bk,x);
                bk=y;
            }
        }
        cout<<A.ans<<"\n";
    }
    return ;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int t;
    cin>>t;
    while(t--) work();
    return 0;
}
```
