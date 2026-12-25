模拟什么的最好了/hec。

我们只需要每一轮三个下注阶段依次实现五个人的策略即可。比较特殊的就是弃牌和全下，这两种情况可以直接跳过策略环节。还有就是每一个人选择是否跟注后都要判断一下

对于牌型的比较，可以使用一个评分器给牌型评分。七张牌的最优牌型可以枚举不用的两张，取评分最大的即可。

对于牌的处理，将点数和花色分开处理比较好。比较两张牌的点数建议写一个辅助函数，对于顺子中的 Ace 要特殊处理。

::::info[代码]
```
#include <bits/stdc++.h>
#define ll long long
using namespace std;
int val(int x)
{
	return x == 1 ? 14 : x;
}
struct Card
{
	int suit, pts;
	bool operator==(const Card x)
	{
		return x.suit == suit && x.pts == pts;
	}
};
Card convert(int x)
{
	int s, p;
	s = (x - 1) / 13 + 1;
	p = (x - 1) % 13 + 1;
	return { s, p };
}
bool cmp(Card a, Card b)
{
	return a.pts == b.pts ? a.suit < b.suit : val(a.pts) < val(b.pts);
}
int diff(Card a, Card b)
{
	return abs(val(a.pts) - val(b.pts));
}
int pattern(Card a[])
{
	int high;
	bool one_pair = 0, three = 0, striaght = 1, flush = 1;
	sort(a + 1, a + 6, cmp);
	high = a[5].pts;
	for (int i = 1; i < 5; i++)
	{
		if (diff(a[i], a[i + 1]) == 0)
		{
			one_pair = 1;
		}
		if (i < 4 && diff(a[i], a[i + 1]) == 0 && diff(a[i + 1], a[i + 2]) == 0)
		{
			three = 1;
		}
		if (diff(a[i], a[i + 1]) != 1)
		{
			striaght = 0;
		}
		if (a[i].suit != a[i + 1].suit)
		{
			flush = 0;
		}
	}
	if (high == 1)
	{
		high += 13;
	}
	if (flush)
	{
		return 80 + high;
	}
	if (a[5].pts == 1 && a[1].pts == 2 && a[2].pts == 3 && a[3].pts == 4 && a[4].pts == 5)
	{
		high = 5;
		striaght = 1;
	}
	if (striaght)
	{
		return 60 + high;
	}
	if (three)
	{
		for (int i = 1; i < 4; i++)
		{
			if (diff(a[i], a[i + 1]) == 0 && diff(a[i + 1], a[i + 2]) == 0)
			{
				high = a[i].pts;
				break;
			}
		}
		if (high == 1)
		{
			high += 13;
		}
		return 40 + high;
	}
	if (one_pair)
	{
		high = 0;
		for (int i = 1; i < 5; i++)
		{
			if (diff(a[i], a[i + 1]) == 0)
			{
				high = max(high, val(a[i].pts));
			}
		}
		return 20 + high;
	}
	return high;
}
int best(Card a[])
{
	Card tmp[10] = {};
	int res = 0;
	for (int i = 1; i < 7; i++)
	{
		for (int j = i + 1; j <= 7; j++)
		{
			int cnt = 0;
			for (int k = 1; k <= 7; k++)
			{
				if (k != i && k != j)
				{
					tmp[++cnt] = a[k];
				}
			}
			res = max(res, pattern(tmp));
		}
	}
	return res;
}
int bestx(Card a[])
{
	Card tmp[10] = {};
	int res = 0;
	for (int i = 1; i <= 6; i++)
	{
		int cnt = 0;
		for (int k = 1; k <= 6; k++)
		{
			if (k != i)
			{
				tmp[++cnt] = a[k];
			}
		}
		res = max(res, pattern(tmp));
	}
	return res;
}
int chip[10], jackpot;
Card c[20];
Card hand[10][5];
Card pub[10];
bool fold[10], all_in[10];
signed main()
{
	ios::sync_with_stdio(false), cin.tie(0);
	for (int i = 1; i <= 5; i++)
	{
		chip[i] = 100;
	}
	int T;
	cin >> T;
	while (T--)
	{
		for (int i = 1; i <= 5; i++)
		{
			all_in[i] = 0;
			fold[i] = 0;
			hand[i][1] = hand[i][2] = { 0, 0 };
			pub[i] = { 0, 0 };
		}
		for (int i = 1, x; i <= 15; i++)
		{
			cin >> x;
			c[i] = convert(x);
		}
		int cnt = 0;
		for (int i = 1; i <= 5; i++)
		{
			if (chip[i] == 0)
			{
				fold[i] = 1;
				continue;
			}
			hand[i][1] = c[++cnt];
			hand[i][2] = c[++cnt];
		}
		for (int i = 1; i <= 5; i++)
		{
			pub[i] = c[++cnt];
		}
		// Round 1
		for (int i = 1; i <= 5; i++)
		{
			if (all_in[i] || fold[i])
			{
				continue;
			}
			if (i == 1)
			{
				if (chip[1] < 15)
				{
					fold[1] = 1;
				}
				else if (hand[1][1].suit == hand[1][2].suit)
				{
					jackpot += 5;
					chip[1] -= 5;
				}
				else
				{
					fold[1] = 1;
				}
			}
			if (i == 2)
			{
				if (chip[i] >= 15)
				{
					jackpot += 5;
					chip[2] -= 5;
				}
				else if (hand[2][1].pts == 1 && hand[2][2].pts == 1)
				{
					all_in[2] = 1;
					jackpot += chip[2];
					chip[2] = 0;
				}
				else
				{
					fold[2] = 1;
				}
			}
			if (i == 3)
			{
				if ((hand[3][1].pts == 1 || hand[3][2].pts == 1) || (diff(hand[3][1], hand[3][2]) < 3))
				{
					if (chip[3] >= 15)
					{
						jackpot += 5;
						chip[3] -= 5;
					}
					else
					{
						all_in[3] = 1;
						jackpot += chip[3];
						chip[3] = 0;
					}
				}
				else
				{
					fold[3] = 1;
				}
			}
			if (i == 4)
			{
				if (val(hand[4][1].pts) > 11 || val(hand[4][2].pts) > 11)
				{
					if (chip[4] >= 15)
					{
						jackpot += 5;
						chip[4] -= 5;
					}
					else
					{
						all_in[4] = 1;
						jackpot += chip[4];
						chip[4] = 0;
					}
				}
				else
				{
					fold[4] = 1;
				}
			}
			if (i == 5)
			{
				int cntf = 0;
				for (int i = 1; i <= 4; i++)
				{
					cntf += fold[i];
				}
				if (cntf == 3)
				{
					if (chip[5] >= 15)
					{
						jackpot += 5;
						chip[5] -= 5;
					}
					else
					{
						all_in[5] = 1;
						jackpot += chip[5];
						chip[5] = 0;
					}
				}
				else
				{
					fold[5] = 1;
				}
			}
			int cnt_fold = 0;
			for (int i = 1; i <= 5; i++)
			{
				cnt_fold += fold[i];
			}
			if (cnt_fold == 4)
			{
				for (int i = 1; i <= 5; i++)
				{
					if (!fold[i])
					{
						chip[i] += jackpot;
						jackpot = 0;
						break;
					}
				}
				continue;
			}
		}
		// Round 2
		for (int i = 1; i <= 5; i++)
		{
			if (all_in[i] || fold[i])
			{
				continue;
			}
			if (i == 1)
			{
				jackpot += 5;
				chip[1] -= 5;
			}
			if (i == 2)
			{
				Card tmp[10] = {};
				tmp[1] = hand[2][1];
				tmp[2] = hand[2][2];
				tmp[3] = pub[1];
				tmp[4] = pub[2];
				tmp[5] = pub[3];
				if (pattern(tmp) >= 20)
				{
					jackpot += 5;
					chip[2] -= 5;
				}
				else
				{
					bool f = 0;
					for (int i = 1; i <= 52; i++)
					{
						for (int k = 1; k <= 5; k++)
						{
							if (convert(i) == tmp[k])
							{
								continue;
							}
							if (f)
							{
								break;
							}
							tmp[6] = convert(i);
							if (bestx(tmp) >= 60)
							{
								f = 1;
							}
						}
					}
					if (f)
					{
						jackpot += 5;
						chip[2] -= 5;
					}
					else
					{
						fold[2] = 1;
					}
				}
			}
			if (i == 3)
			{
				if (pub[1].pts == pub[2].pts)
				{
					if (pub[1].pts == hand[3][1].pts || pub[1].pts == hand[3][2].pts)
					{
						jackpot += 5;
						chip[3] -= 5;
					}
					else
					{
						fold[3] = 1;
					}
				}
				else if (pub[2].pts == pub[3].pts)
				{
					if (pub[2].pts == hand[3][1].pts || pub[2].pts == hand[3][2].pts)
					{
						jackpot += 5;
						chip[3] -= 5;
					}
					else
					{
						fold[3] = 1;
					}
				}
				else if (pub[1].pts == pub[3].pts)
				{
					if (pub[1].pts == hand[3][1].pts || pub[1].pts == hand[3][2].pts)
					{
						jackpot += 5;
						chip[3] -= 5;
					}
					else
					{
						fold[3] = 1;
					}
				}
				else
				{
					jackpot += 5;
					chip[3] -= 5;
				}
			}
			if (i == 4)
			{
				int mx = max({ val(pub[1].pts), val(pub[2].pts), val(pub[3].pts) });
				if (val(hand[4][1].pts) >= mx || val(hand[4][2].pts) >= mx)
				{
					jackpot += 5;
					chip[4] -= 5;
				}
				else
				{
					fold[4] = 1;
				}
			}
			if (i == 5)
			{
				jackpot += 5;
				chip[5] -= 5;
			}
			int cnt_fold = 0;
			for (int i = 1; i <= 5; i++)
			{
				cnt_fold += fold[i];
			}
			if (cnt_fold == 4)
			{
				for (int i = 1; i <= 5; i++)
				{
					if (!fold[i])
					{
						chip[i] += jackpot;
						jackpot = 0;
						break;
					}
				}
				continue;
			}
		}
		// Round 3
		for (int i = 1; i <= 5; i++)
		{
			if (all_in[i] || fold[i])
			{
				continue;
			}
			if (i == 1)
			{
				Card tmp[10] = {};
				tmp[1] = hand[1][1];
				tmp[2] = hand[1][2];
				for (int i = 1; i <= 5; i++)
				{
					tmp[i + 2] = pub[i];
				}
				if (best(tmp) >= 20)
				{
					jackpot += 5;
					chip[1] -= 5;
				}
				else
				{
					fold[1] = 1;
				}
			}
			if (i == 2)
			{
				int cnt_suit[5] = {};
				bool f = 1;
				for (int i = 1; i <= 5; i++)
				{
					cnt_suit[pub[i].suit]++;
				}
				for (int i = 1; i <= 4; i++)
				{
					if (cnt_suit[i] >= 4)
					{
						f = 0;
					}
				}
				if (f)
				{
					jackpot += 5;
					chip[2] -= 5;
				}
				else
				{
					fold[2] = 1;
				}
			}
			if (i == 3)
			{
				jackpot += 5;
				chip[3] -= 5;
			}
			if (i == 4)
			{
				Card tmp[10] = {};
				tmp[1] = hand[4][1];
				tmp[2] = hand[4][2];
				for (int i = 1; i <= 5; i++)
				{
					tmp[i + 2] = pub[i];
				}
				if (best(tmp) >= 40)
				{
					jackpot += 5;
					chip[4] -= 5;
				}
				else if (best(tmp) >= 20)
				{
					int x = best(tmp);
					sort(pub + 1, pub + 6, cmp);
					if (x - 20 > val(pub[3].pts))
					{
						jackpot += 5;
						chip[4] -= 5;
					}
					else
					{
						fold[4] = 1;
					}
				}
				else
				{
					fold[4] = 1;
				}
			}
			if (i == 5)
			{
				jackpot += 5;
				chip[5] -= 5;
			}
			int cnt_fold = 0;
			for (int i = 1; i <= 5; i++)
			{
				cnt_fold += fold[i];
			}
			if (cnt_fold == 4)
			{
				for (int i = 1; i <= 5; i++)
				{
					if (!fold[i])
					{
						chip[i] += jackpot;
						jackpot = 0;
						break;
					}
				}
				continue;
			}
		}
		int winner = 0, mx = 0;
		for (int i = 1; i <= 5; i++)
		{
			if (fold[i])
			{
				continue;
			}
			Card tmp[10] = {};
			tmp[1] = hand[i][1];
			tmp[2] = hand[i][2];
			for (int j = 1; j <= 5; j++)
			{
				tmp[j + 2] = pub[j];
			}
			if (best(tmp) >= mx)
			{
				mx = best(tmp);
				winner = i;
			}
		}
		chip[winner] += jackpot;
		jackpot = 0;
	}
	for (int i = 1; i <= 5; i++)
	{
		cout << chip[i] << "\n";
	}
	return 0;
}
// さあ、賭ケグルイましょう
```
::::

最后，不要赌博！！。
