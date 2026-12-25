疑似取得了排除出题人咖啡喵外的首杀？

:::info[sth. interesting]
第一版推错结论写了个维护左侧深度最值。没过样例。

第二版推对结论写了个维护左侧子树大小。能过样例。  
交了一发然后发现看错题了，这两版都看错了。

> **左侧**的兄弟中最靠**右**的一个。

警钟为谁而鸣。
:::

---

容易发现不满足条件的节点会发生若干次变换从而变得满足条件，而满足条件的节点会一直满足条件。

然后这个条件和子孙无关，所以可以不用管右侧变换挂上来的点和原有的子节点。

因为只和兄弟有关，和父亲以上的祖先无关，所以当前点的变换次数与父亲如何变换无关。

一次变换后，当前点接到了左侧最近的那棵兄弟树的根上，也就是原先的兄弟上。

兄弟变为父亲，所以兄弟怎么变也与我无关。

然后原先接在这里的因为变换只会留下稳定的那一个。

根据变换的定义，显然一个点在变换中只会被一个点改接。于是我将沿着左边的稳定的点一路上爬。

因为总是慢一轮变换，所以最后相当于我爬的是左侧这棵树被压扁成链的情况。

此时变换次数实际上是紧邻的左侧这棵树的大小。

整张图的答案是所有点变换次数的最大值。

以某个点为根的子树能被计入答案考虑当且仅当它有右邻居。

于是只有最右翼的不能考虑。

我们把最右边的这条链以栈的形式维护出来，它们可以凭借作为右邻居的方式来产生贡献。

我们用并查集维护和这条链上的点相邻的点的子树大小，显然这样的做法是所有不涉及右翼点的选取子树大小最优的方案，然后根据这样维护每个链上节点贡献出的最大值即可。

答案单调不降所以直接用一个变量从头记到尾即可。

做完了……吗？

时间复杂度显然可以做到 $O(n)$，但是我们无法直接使用 `cin` 通过本题。

不过关同步流就可以过了。

所以只要你不写出：

```cpp
ios::sync_with_stdio(0);
cin.tie(),cout.tie();// 这句话根本没有对程序产生任何影响！
```

这种意义不明的假关流，这题是简单的。~~谁被这玩意卡了 2h 呢？~~

---

**代码：**

哦对了我写的比较丑所以实现多了个 `map`，时间复杂度 $O(n\log n)$。

卡卡常可以跑到 181ms，但是同步流写挂会把 181ms 的代码挂成 1.20s，望周知。

```cpp
#include<bits/stdc++.h>
#define N 1000005
using namespace std;
int fa[N];
int find(int x){
    return x==fa[x]?x:fa[x]=find(fa[x]);
}
map<int,bool>in;
int st[N],top;
vector<int>ve[N];
int ans[N];
int siz[N];
int ret;
int up[N];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int n;
    cin>>n;
    n++;
    for(int i=1;i<=n;i++)fa[i]=i;
    st[++top]=1,in[1]=1;
    for(int i=2;i<=n;i++){
        int x;
        cin>>x;
        up[i]=x;
        siz[i]=1;
        if(in[x]){
            while(x!=st[top]){
                for(int j=0;j<ve[st[top]].size();j++)
                siz[st[top]]+=siz[ve[st[top]][j]],fa[find(ve[st[top]][j])]=find(st[top]);
                ans[st[top-1]]=max(ans[st[top-1]],siz[st[top]]);
                in[st[top]]=0;
                top--;
                ret=max(ret,ans[st[top]]);
            }
            ret=max(ret,ans[x]);
            st[++top]=i;
            in[i]=1;
            ve[x].push_back(i);
        }else{
            fa[find(i)]=find(x);
            siz[find(i)]++;
            ans[up[find(i)]]=max(ans[up[find(i)]],siz[find(i)]);
            ret=max(ret,ans[up[find(i)]]);
        }
        cout<<ret<<'\n';
    }
    return 0;
}
//「葛力克本人已经不在了，但如你所见，葛力克葛雷克拉可还活在他们心里。
// 正因为每一条生命都很短暂，才会有许多事物被下一代继承。
// 绿鬼族真是不错的生命，总是闪耀著光辉。」
```
