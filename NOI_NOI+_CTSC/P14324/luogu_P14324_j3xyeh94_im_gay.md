:::info[小剧场]
+ ~~看了别的题解之后发现这道题好简单啊，来水一个题解（大雾）~~
+ 我去写完了！
+ 怎么样例都没过……
+ 写假了！
+ 过了……
:::

考虑直接贪心。

---

如果 $\forall x,y \in [l,r] \cap \mathbb Z, h_x=h_y$，则称 $[l,r]$ 为**平地区间**。原序列可刻画为若干个**极大**平地区间。

一个平地区间在操作后肯定还是一个平地区间，不然不如不操作。然后对于一个极大平地区间，它可能会和两边的极大平地区间合并，所以类似 ODT 的操作，我们维护当前平地区间集合。

然后设连续三段平地区间 $A_1,A_2,A_3$ 的高度分别为 $h_1,h_2,h_3$，其中 $h_2$ 严格最小。此时我们要考虑是否上移 $h_2$。操作发生当且仅当 $2c \Delta h - \text{cost}$ 最大且非负，其中 $0< \Delta h \le \min(h_1,h_3)-h_2$。特别地，如果当前平地区间 $A$ 是最左/最右的那个，则设存在的邻居为 $A'$。操作发生当且仅当 $c \Delta h - \text{cost}$ 最大且非负，其中 $0 < \Delta h \le h'-h$。

这个用链表维护平地区间连通情况，用任意数据结构维护可操作的平地区间就做完了。

---

然后发现这个 $\text{cost}$ 不是很好维护。假设当前平地区间内的数上升幅度分别是 $\Delta_1,\Delta_2,\cdots,\Delta_m$，则当前上移 $x$ 代价

$$\begin{aligned}&\sum\limits_{i=1}^m (\Delta_i+x)^2-\sum\limits_{i=1}^m \Delta_i^2\\=&2x\sum\limits_{i=1}^m \Delta_i+mx^2\end{aligned}$$

所以维护区间 $\Delta$ 总和即可。上面的判断条件（以 $A_1,A_2,A_3$ 的 case 为例）也就是

$$2cx-2x \sum\limits \Delta-\text{len} \cdot x^2$$

最大。这是个二次函数的形式，最值处

$$x =-\dfrac{b}{2a}=\dfrac{\sum \Delta-c}{\text{len}}$$

对 $\min(h_1,h_3)-h_2$ 取 $\min$ 即可。这个不是整点的话考虑分讨一下即可。

时间复杂度 $\mathcal O(n)$。

---

代码超级难写。下给出参考实现。

:::success[核心代码]
```cpp
struct node{int l,r,h,prv,nxt,Delta;bool del;}seg[N];
int y(int a,int b,int x){return a*x*x+b*x;} // 计算二次函数值
int legal(int i){ // 向上合并更优且能向上
    int j=seg[i].prv,k=seg[i].nxt,T=min(seg[j].h,seg[k].h)-seg[i].h;
    int a=-(seg[i].r-seg[i].l+1),b=2*c-2*seg[i].Delta;
    if(!j||!k)b-=c,T=seg[j+k].h-seg[i].h;
    if(T<0)return 0;
    double x=-(double)b/(2*a);
    int x_star=x;
    if(y(a,b,x_star)<y(a,b,x_star+1))x_star++;
    if(x_star>=T)x_star=T;
    if(y(a,b,x_star)>=0)return x_star;
    return 0;
}
int calc(int x,int T){ // 计算当前贡献
    int y=seg[x].prv,z=seg[x].nxt;
    int ret=2*T*seg[x].Delta+(seg[x].r-seg[x].l+1)*T*T-c*T;
    if(y&&z)ret-=c*T;
    seg[x].Delta+=(seg[x].r-seg[x].l+1)*T;
    seg[x].h+=T;
    return ret;
}
void del(int x){ // 删除链表节点
    int y=seg[x].prv,z=seg[x].nxt;
    seg[y].nxt=z,seg[z].prv=y,seg[x].del=1;
}
signed main(){
    seg[0].h=0x3f3f3f3f; // 防止和 border 合并
    for(int i=1;i<=n;i++){
        int j=i;
        while(j<n&&h[j+1]==h[i])j++;
        // [i,j] 是平地区间
        seg[++cnt]={i,j,h[i],0,0,0};
        seg[cnt].prv=cnt-1;
        seg[cnt-1].nxt=cnt;
        if(cnt>1)ans+=c*abs(seg[cnt].h-seg[cnt-1].h);
        i=j;
    }
    queue<PII>q;
    for(int i=1;i;i=seg[i].nxt){
        int tmp=legal(i);
        if(tmp)q.push({i,tmp});
    }
    while(!q.empty()){
        int o=q.front().first,H=q.front().second;
        q.pop();
        ans+=calc(o,H);
        int x=seg[o].prv,y=seg[o].nxt;
        if(seg[x].h<min(seg[x].h,seg[y].h))continue; // 无法合并
        del(o);
        if(seg[x].h<seg[y].h)seg[x].r=seg[o].r,seg[x].Delta+=seg[o].Delta;
        else if(seg[x].h>seg[y].h)seg[y].l=seg[o].l,seg[y].Delta+=seg[o].Delta;
        else del(y),seg[x].r=seg[y].r,seg[x].Delta+=seg[o].Delta+seg[y].Delta;
        int t1=legal(x),t2=legal(y);
        if(!seg[x].del&&t1>0)q.push({x,t1});
        if(!seg[y].del&&t2>0)q.push({y,t2});
    }
    cout<<ans;
}
```
:::
