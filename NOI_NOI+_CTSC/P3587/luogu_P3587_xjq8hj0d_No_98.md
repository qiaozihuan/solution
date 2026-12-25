异或哈希例题。

对于这种要么全取要么不取的题目，适合用异或哈希。具体地，对于每种颜色，我们希望给每个珠子赋一个随机权值，满足同一种颜色所有权值异或起来为 $0$。可以证明哈希冲突的概率很小。

因此，每一组异或前缀和相等的数对都唯一对应一种合法方案。将异或前缀和离散化后用桶统计就做完了第一问。

至于第二问，对每个异或值 $xor$ 开一个队列 $q_{xor}$，存储所有前缀异或和为 $xor$ 的珠子下标，使得队列单调递增。从左到右扫描，当扫到 $i$ 时，不断取出队首直到队首为最大的 $j$ 使得 $i-j \ge \lceil \frac{n}{2} \rceil$。这样做，可以使得项链的两半长度差值尽可能小，我们用其更新答案。同时，对于队首的下一项，就是最大的 $j$ 使得 $i-j < \lceil \frac{n}{2} \rceil$，出于同样的理由，也用其更新答案。最后，加入 $i$。

由于 STL 自带的 queue 不支持访问队首的下一项，我们可以用 vector 来模拟。

代码主体如下：

```
for(int i=1;i<=n;i++){
    sum[i]=lower_bound(s+1,s+len+1,sum[i])-s;
    res1+=num[sum[i]];
    int top=0;
    while(head[sum[i]]<q[sum[i]].size()&&i-q[sum[i]][head[sum[i]]]>=(n+1)/2){
        top=q[sum[i]][head[sum[i]]];
        res2=min(1ll*abs(n-2*(i-top)),res2);
        head[sum[i]]++;
    }
    if(head[sum[i]]<q[sum[i]].size()) res2=min(1ll*abs(n-2*(i-q[sum[i]][head[sum[i]]])),res2);
    if(top) head[sum[i]]--;
    q[sum[i]].push_back(i);
    num[sum[i]]++;
} 
```
:)
