(Draft // In progress)

# Freelance Board - Work Coin

Free Lance Board is a freelance work platform, built on Ethereum Smart Contracts. 

# Introduction

There are solutions currently available which boast large user bases, all of whom make a steady secondary or even primary income from using their skills to complete online work. Work can range from programming, writing, digital asset creation, voice acting, video creation, editing, and so on. In essence, any form of work that can be submitted via a computer. The employers get inexpensive work without the need to spend time and money searching for a candidate, and have no obligation to hire them on full-time.

Say a small equipment renting company wants to setup a website but has no experience in that area, and will never have to do any web development work in the future. Instead of hiring a web developer for the short term, they could hire someone from a freelance board.

The problem with existing solutions is trust. Inevitably there will be times of dispute between employer and worker. The Employer may not be satisfied with the quality of work or maybe the work was submitted late. The worker may start submitting content that the employer thinks is wrong, but perhaps the worker has actually followed the given instructions well and it is not their fault. 

There is also distrust of the platforms bidding systems. Well established companies are given API access to automatically bid on jobs before any 'small guys' get a chance, or in even worse cases the platform may be actually posting jobs that don't exist at all and making workers bid their tokens, losing money for nothing.

Building a platform built on smart contacts has the potential to fix all these problems. Blockchain technology is intrinsically transparent, preventing any foul-play from the platform perspective. Freelance Board // Work Coin provides a seamless solution to the distrust between worker and employer as well, and provides the highest available level of safety for both parties funds.

# Contract Life-cycle

Employer creates a new job posting including a detailed description of the required work and the amount they're willing to pay to have it done.

Freelancers bid on the job. Workers can bid any amount they see fit, above or below what the employer wanted to pay. Likely this will be based on the workers experience in the field. Each worker has a profile that should include their LinkedIn, portfolio website, etc.

The employer chooses the worker. They then discuss the fine details of the required work, this gives the worker a chance to modify any sections of the contract that may cause issue.

The employer deposits the full sum of the agreed upon work price, as well as a review-deposit, into the contract.

The worker completes the work according to the agreed-upon contract. Potentially, some funds may be allocated to the worker's account inside the contract if both parties agreed upon mile-stone payouts.

Once work is complete, the employer gets their review-deposit back and the full payment is transferred to the worker.

If there is a conflict in any stage after work has commenced, the contract enters a review state. This causes the sum of the review-deposit, as well as the same amount subtracted from the work payout, to be stored in a 'reviewers' account in the contract.

In the review state, the contract re-opens for bidding by reviewers. A reviewer gets access to all the submitted documents, terms of agreement and conversations between employer and worker. A reviewer can stake their tokens to say "I know I can resolve this issue". 

If they resolve the conflict, they get the amount locked in the 'reviewers' account, as well as their stake back. If they fail to resolve the conflict, their stake is put into the reviewers account and it is once again opened for bidding by reviewers.

Once the conflict is resolved, the worker and employer will be returned the amount's agreed upon through the review process and the contract is closed.

# Technology

## Freelance Board Platform

The Freelance board platform will be built using Ethereum's Solidity language. This ensures that it is built using already well-proven technology and has a large open-source community constantly checking it for security flaws and adding new features. The smart contracts written with Solidity execute on the Ethereum blockchain, providing full transparency and making the contracts immutable once any action is submitted. This immutability ensures that neither employer, worker or reviewer can tamper with submitted work or past conversations.

The contracts also hold funds, and allocate them to the respective internal accounts until the contract is terminated. This heavily discourages foul play. 

Ethereum's Web3 API allows a user to interact with contracts directly from their browser without having to ever put their private keys into a webpage. This of course puts a requirements on users that they have the Ethereum network running on their machine or access the site via the Mist browser or something similar. 

The goal is to have user's authenticate via e-mail and provide 2 factor authentication, likely via google 2fac. This way, even if a user loses access to their private keys on their wallet they can still access the platform.


## Work Coin (WORK)

Work Coin will be an ERC20 standard toke

