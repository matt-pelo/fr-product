
This document outlines all the things that we need to do in order to support our customers in a hands off way. 


# SaaS Readiness 
Sign up (form to create a new channel)
- ✅ Create Channel endpoint
- ❌ Sign up form 

## Channel Mgmt (pricing tiers and features)
- ❌ Pricing Tiers Set up (can we just use our default pricing subscriptions and benefits channel?, tie these teirs to feature sets, Entitlements mapping from plans → feature sets)
- ❌ Channel Details page to see and manage their features (remove features flags and start to add these to actual feature sets per channel)
- ❌ Manage stripe customers subscriptions via stripe customer link in channel details page 
- ❌ Manage upgrade and downgrade functionality as frontro or channel 
- ❌ Auto collect revenue from customer stripe connect account (Add Usage monitoring to stripe and alerts monitoring, payment history, etc)  
- ❌ View Channel billing analytics in the channel details page 
- ❌ Self serve checklist (all the things you need to do before you launch)

## Web channel set up 
- ✅ Domain mapping
- ❌ Email management 
- ❌ Legal Policies 

## IOS Set up 
- ❌ Deploy 
- ❌ Push notification (event system?)
- ❌ Subscription Sync
- ❌ OTP Sync

## Android Set Up 
- Deploy
- ❌ Push notification (event system?)
- ❌ Subscription Sync
- ❌ OTP Sync 


# Feature Readiness  
- Shorts
- Notification Mgmt. (In-App)
- Message Center
- Video + Audio + Subtitle Uploader
- Notification Mgmt. (Push)
- User Attributes management 
- Audience management 
- SSO 
- Scheduled content 
- Courses 
- OTP 
- Community Chat
- Activity Center
- Theming
- AI onboarding
- IAM web
- Go-Live
- Device management 
- 💡 SEO (sitemaps, robots, OG tags, canonical URLs)
- 💡 Markdown pages / blogs/ etc
- 💡 Deep links and universal links from web to mobile apps? 
- 💡 In-app review prompts and rating hooks?
- 💡 Roles and Permission? 
- 💡 Audit logs
- 💡 Transcoding pipeline (HLS/DASH, multiple bitrates, audio-only renditions)?
- 💡 Watchlist / Watch history 
- 💡 Recommendations'
- 💡 coupons
- 💡 Funnel Anayltics  



# Scale Readiness - platform 
- ❌ Autoscaling policies for services and workers; queue/backpressure design?
- ❌ Caching strategy (CDN, edge, API, DB) and rate limiting/abuse prevention?
- ❌ Database sharding/partitioning strategy and read replicas?
- ❌ Backup/restore tested, RTO/RPO targets, disaster recovery runbook?
- ❌ Cost monitoring, tagging, and budget alerts?
- ❌ Blue/green or canary deploys with rollback; feature flag governance?
- ❌ Data retention policies and PII minimization?






