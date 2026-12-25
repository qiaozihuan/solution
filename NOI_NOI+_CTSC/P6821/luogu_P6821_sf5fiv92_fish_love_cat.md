注意到把数列 $A$ 转化为正负交替的形式不影响答案，把 $A$ 中的 $0$ 忽略也不影响答案。设转化后的数列为 $B$，其中有 $c$ 个正数，它们的和是 $s$。显然 $B$ 中没有 $0$。

+ 当 $c\le m$ 时，答案就是 $s$。
+ 当 $c>m$ 时，考虑将 $c$ 变小，也就是把某些正数合并消失。也就是将 $b_{i-1},b_i,b_{i+1}$ 替换成三者之和。我们思考如何计算一次合并的贡献。
  + 当 $b_i>0$ 时，显然不会合并以后加入，最优解是不取，$s$ 会减去 $b_i$。
  + 当 $b_i<0$ 时，显然合掉以后 $s$ 会加上 $b_i$。
+ 可以发现每一步都让 $s$ 减去了 $|b_i|$。

反复执行上述直至 $c\le m$。
 
我们要使结果尽量大，那么就要让每次操作的 $|b_i|$ 尽量小。可以使用优先队列来维护。

至于上下家，我们可以套一个链表维护。

注意特判链头和链尾，以及出队时记得判断是不是已经合掉了。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int shang[100005],xia[100005];
int a[100005],b[100005],top,ans,flc;
struct fish{
	int x,id;
	bool operator<(const fish &wssb)const{
		return abs(x)>abs(wssb.x);
	}
};
priority_queue<fish>q;
bool flag[100005];
signed main(){
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=n;i++)
    cin>>a[i];
    for(int i=1;i<=n;i++){
        if(a[i]){
            if(top){
                if(b[top]<0&&a[i]>0||b[top]>0&&a[i]<0)b[++top]=a[i];
                else b[top]+=a[i];
            }else b[++top]=a[i];
        }
    }
    b[0]=b[top+1]=1e9+7;
    for(int i=1;i<=top;i++)
    if(b[i]>0)ans+=b[i],flc++;
    for(int i=1;i<=top;i++)
    q.push({b[i],i}),shang[i]=i-1,xia[i]=i+1;
    while(flc>m){
        int f=q.top().x,s=q.top().id;
        q.pop();
        if(flag[s])
        continue;
        if(shang[s]!=0&&xia[s]!=top+1||b[s]>0){
            ans-=abs(b[s]),
            flag[shang[s]]=flag[xia[s]]=1,
            b[s]+=b[shang[s]]+b[xia[s]],
            shang[s]=shang[shang[s]],
            xia[shang[s]]=s,
            xia[s]=xia[xia[s]],
            shang[xia[s]]=s;
            q.push({b[s],s}),
            flc--;
        }
    }
    cout<<ans;
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/list?pid=P10478&user=754021)。
