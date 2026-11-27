# Election smart contract

An on-chain voting system written in Solidity. An election commissioner runs the election; voters and candidates register with their wallet addresses, and every vote is recorded on the blockchain.

## How it works

| Function | Who | What it does |
|---|---|---|
| `registerCandidate` | anyone except the commissioner | Register as a candidate (age check, one registration per address, two candidates per election) |
| `registerVoter` | anyone of voting age | Register as a voter (age check, one registration per address) |
| `setVotingPeriod` | commissioner | Set when voting starts and ends |
| `castVote` | voter | Vote once for a candidate, only while voting is open |
| `getVotingStatus` | anyone | Not started, in progress or ended |
| `getCandidateList`, `getVoterList` | anyone | List everyone registered |
| `announceVotingResult` | commissioner | Count the votes and record the winner |
| `emergencyStopVoting` | commissioner | Stop the election at once |

Access rules are enforced with Solidity modifiers (`onlyCommissioner`, `isVotingOver`, `isValidAge`).

## Try it

Open [Remix](https://remix.ethereum.org), paste `election.sol`, compile with Solidity 0.8.x and deploy to the Remix VM. The deploying account becomes the commissioner; switch accounts to register voters and candidates.

*Tech: Solidity*
