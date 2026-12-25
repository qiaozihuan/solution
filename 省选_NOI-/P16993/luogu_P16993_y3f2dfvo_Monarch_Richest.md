# 题意

Julia 每局会看当前所有人中**除自己以外最高分**的那些（个）人选择下注的队伍，并选择这些人选择人数最多的队伍下注，若两个队伍选择人数相同，则任意选择一个队伍。

问：她在最坏情况下（即：下注全输），一定能保持领先（分数大于等于其他人）几局？

# 解题思路

设 Julia 分数为 $J$，其他玩家最高分为 $mx$，则 Julia 领先优势可以用一个值 $need$ 来表示，即：$need = J - mx + 1$。

- 我们可以不显式地具体维护每个人的分数，只关注 $need$ 的变化：
  - 当其他人得分，而 Julia 不得分时，$need$ 减小。
  - 当所有人都不得分或所有人都得分时，$need$ 不变。

如何消耗 $need$？

因为 Julia 总是跟随当前最高分群体的多数派，最坏情况下可以安排其他人使多数猜错、少数猜对，这样 Julia 不得分，但少数派会得分并可能成为新的最高分群体，从而消耗 $need$。

### 分层压缩

- 为高效模拟，我们只关心其他玩家相对当前 $mx$ 的分数差距，并将其存入数组 $d$。
- 将其排序后，我们将相同差距的人合为一层，分别用 $pos_k$ 表示第 $k$ 层的差距值，用 $cnt_k$ 表示第 $k$ 层的人数，之后便仅关注层与层之间的动态变化。
- 设当前 $mx$ 分人数为 $cur$，$down$ 为分数比 $mx$ 小 $1$ 的人数，设 $h = \log(\lfloor cur/2 \rfloor)$。
  - 若 $cur > 1$：
    我们贪心地让一小半人猜对、一大半人猜错（Julia 跟随一大半错的，所以不得分），使得 $mx$ 增加 $1$，$need$ 减少 $1$，$down$ 增加 $\lceil cur/2 \rceil$，$cur$ 变为 $\lfloor cur/2 \rfloor$（严格来说可以通过 $h$ 场使 $cur$ 变为 $1$）。执行 $h$ 轮后，$need \gets need - h$，$down \gets down + cur - 1$，$cur \gets 1$；若 $need < h$，则直接输出剩余场数。
  - 若 $cur = 1$ 且 $down > 0$：
    我们贪心地安排唯一最高分猜错，全部比 $mx$ 低 $1$ 分的人猜对，即 $cur = down + 1$，使得 $cur > 1$，能继续执行减半操作。

所以我们把一次“追平 + 后续减半”看作一个完整的迭代：

- 消耗场数：$1 + \lfloor \log_2(down + 1) \rfloor$。
- 消耗 $need$：$\lfloor \log_2(down + 1) \rfloor$。

迭代结束后，$cur$ 又回到 $1$，$down$ 不变，$gap$ 减 $1$（因为所有落后层都前进 $1$ 分）。

### 层之间的差距与批量优化

- 设当前处理第 $now$ 层，$gap$ 为当前层与下一层之间的差距（即 $gap = pos_{now+1} - pos_{now}$），若没有下一层，则令 $gap$ 为一个极大值。
- 当 $down > 0$ 且有下一层时：
  - 若 $gap$ 很大，我们可以连续进行多个完整的“追平 + 减半”迭代，直到 $gap$ 即将减到 $0$（即下一层即将追平）。

设一个完整迭代消耗 $need$ 为 $h = \lfloor \log_2(down + 1) \rfloor$，场数为 $h + 1$。
可以批量跳过的完整迭代次数为 $t = \min\left(gap - 1, \left\lfloor \frac{need - 1}{h} \right\rfloor\right)$（必须 $O(1)$ 跳过，否则会超时 ~~别问我怎么知道的~~）。跳过这些迭代后，手动执行一次追平场，使 $gap$ 减 $1$。如果 $gap$ 变为 $0$，说明下一层已经追平，将其人数合并到当前最高分群体中，并更新 $now$ 和 $gap$。

- 当 $down > 0$ 且没有下一层时：
  此时可以无限进行“追平 + 减半”，直接用除法计算剩余需要的完整迭代次数，然后处理剩余部分即可。
- 当 $down = 0$ 且有下一层时：
  - 当前最高分只有 $1$ 人，且没有人落后 $1$ 分。此时最高分群体无法内部变化，只能等待下一层经过 $gap$ 场全部追上（这些场中最高分者不得分，Julia 也不得分，故 $need$ 不变）。追上后，$cur = cnt_{now+1} + 1$。
- 若无下一层，则无法继续推进，结束模拟。

### 最终答案

整个模拟累计的 $ans$ 是直到某个人严格超过 Julia 所需的总场数，包括最后一场导致失去领先的比赛。题目要求的是还能保证领先的场数，即失去领先前的场数，因此输出 $ans - 1$。

复杂度分析：

- 排序时间 $O(n \log n)$。
- 主循环中，每层最多被合并一次，$now$ 单调递增；因批量跳过，单次迭代为 $O(1)$，因此总循环复杂度 $O(n)$。
总时间复杂度 $O(n \log n)$，空间复杂度 $O(n)$。本题 $n \le 10^5$，时间、空间均足以通过本题。

:::success[[AC](https://www.luogu.com.cn/record/294703217) code]
```cpp lines-number
#include<bits/stdc++.h>
typedef long long ll;
using namespace std;
const ll MAXN=1e5+5,INF=(1LL<<62);
int n,m,now;
ll J,mx,need,cur,down,ans,gap;
ll p[MAXN],d[MAXN];
vector<ll>pos,cnt;
int main()
{
	ios::sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr);
	cin>>n;
	for(int i=1;i<=n;i++)
		cin>>p[i];
	J=p[1];
	for(int i=2;i<=n;i++)
		mx=max(mx,p[i]);
	need=J-mx+1;
	for(int i=2;i<=n;i++)
		d[i-2]=mx-p[i];
	sort(d,d+n-1);
	for(int i=0;i<n-1;i++)
	{
		if(pos.empty()||pos.back()!=d[i])
			pos.push_back(d[i]),cnt.push_back(1);
		else
			cnt.back()++;
	}
	m=pos.size(),cur=cnt[0],gap=(m>1?pos[1]-pos[0]:INF);
	while(need>0&&now<m)
	{
		if(cur>1)
		{
			int h=__lg((unsigned)cur);
			if(need<=h)
			{
				ans+=need,need=0;
				break;
			}
			need-=h,ans+=h,down+=cur-1,cur=1;
		}
		else
		{
			if(down>0)
			{
				if(now+1<m)
				{
					int h=__lg((unsigned)(down+1));
					if(need<=h)
					{
						ans+=need+1,need=0;
						break;
					}
					ll t=min(gap-1,(need-1)/h);
					if(t>0)
						ans+=t*(1+h),need-=t*h,gap-=t;
					ans++,gap--,cur=down+1,down=0;
					if(gap==0)
						cur+=cnt[now+1],now++,gap=(now+1<m?pos[now+1]-pos[now]:INF);
				}
				else
				{
					int h=__lg((unsigned)(down+1));
					if(need<=h)
					{
						ans+=need+1;
						need=0;
						break;
					}
					ll t=(need-1)/h;
					ans+=t*(1+h),need-=t*h;
					ans+=need+1,need=0;
					break;
				}
			}
			else
			{
				if(now+1<m)
					ans+=gap,cur=cnt[now+1]+1,now++,gap=(now+1<m?pos[now+1]-pos[now]:INF);
				else
					break;
			}
		}
	}
	cout<<ans-1<<'\n';
	return 0;
}
```
:::

---
