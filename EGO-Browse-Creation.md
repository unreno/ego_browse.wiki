
## EGO Browse Creation

The following are simply notes on the initial creation.
They hold no actual value at this time but are kept here ...


### For Posterity's Sake


Noted EgoWeb oddities.
interviewId isn't always an INT.
active isn't always an INT.
interviewers table has interviewerId

```BASH
rails generate scaffold AlterList studyId:integer name:text email:text ordering:integer interviewerId:integer  --no-migration --no-assets --no-jbuilder
rails generate scaffold AlterPrompt studyId:integer afterAltersEntered:integer display:text --no-migration --no-assets --no-jbuilder
rails generate scaffold Alter active:integer ordering:integer name:text interviewId:text alterListId:integer --no-migration --no-assets --no-jbuilder
rails generate scaffold Answer active:integer questionId:integer interviewId:integer alterId1:integer alterId2:integer value:text otherSpecifyText:text skipReason:text studyId:integer questionType:text answerType:text --no-migration --no-assets --no-jbuilder
rails generate scaffold AnswerList active:integer listName:text studyId:integer listOptionNames:text --no-migration --no-assets --no-jbuilder
rails generate scaffold Expression active:integer name:text type:text operator:text value:text resultForUnanswered:boolean studyId:integer questionId:integer --no-migration --no-assets --no-jbuilder
rails generate scaffold Graph interviewId:integer expressionId:integer nodes:text params:text --no-migration --no-assets --no-jbuilder
rails generate scaffold Interview active:boolean studyId:integer completed:integer start_date:integer complete_date:integer --no-migration --no-assets --no-jbuilder
rails generate scaffold Interviewers studyId:integer interviewerId:integer --no-migration --no-assets --no-jbuilder
rails generate scaffold Legend studyId:integer questionId:integer shape:string label:string color:string size:integer ordering:integer --no-migration --no-assets --no-jbuilder
rails generate scaffold MatchedAlter studyId:integer alterId1:integer alterId2:integer matchedName:string --no-migration --no-assets --no-jbuilder
rails generate scaffold Note interviewId:integer expressionId:integer alterId:string notes:text --no-migration --no-assets --no-jbuilder
rails generate scaffold OtherSpecify optionId:integer interviewId:integer value:string alterId:integer --no-migration --no-assets --no-jbuilder
rails generate scaffold Question active:integer title:text prompt:text preface:text citation:text subjectType:text answerType:text askingStyleList:boolean ordering:integer otherSpecify:boolean noneButton:text allButton:text pageLevelDontKnowButton:text pageLevelRefuseButton:text dontKnowButton:boolean refuseButton:boolean allOptionString:text uselfExpression:text minLimitType:text minLiteral:integer minPrevQues:text maxLimitType:text maxLiteral:integer maxPrevQues:text minCheckableBoxes:integer maxCheckableBoxes:integer withListRange:integer listRangeString:text minListRange:integer maxListRange:integer timeUnits:integer symmetric:integer keepOnSamePage:integer studyId:integer answerReasonExpressionId:integer networkRelationshipExprId:integer networkParams:text networkNColorQId:integer networkNSizeQId:integer networkEColorQId:integer networkESizeQId:integer useAlterListField:text javascript:text --no-migration --no-assets --no-jbuilder
rails generate scaffold QuestionOption active:integer studyId:integer questionId:integer name:text value:text ordering:integer otherSpecify:boolean --no-migration --no-assets --no-jbuilder
rails generate scaffold Study active:integer name:text introduction:text egoIdPrompt:text alterPrompt:text conclusion:text minAlters:integer maxAlters:integer valueRefusal:integer valueDontKnow:integer valueLogicalSkip:integer valueNotYetAnswered:integer modified:datetime multiSessionEgoId:integer useAsAlters:boolean restrictAlters:boolean fillAlterList:boolean created_date:integer closed_date:integer status:integer userId:integer hideEgoIdPage:boolean style:text javascript:text footer:text --no-migration --no-assets --no-jbuilder
rails generate scaffold User email:text password:text name:text lastActivity:datetime permissions:integer --no-migration --no-assets --no-jbuilder
```

For some reason after running this, some field names were corrupt?
I think that that may have been a cut-n-paste issue.
Testing pointed them out and I editted them.

I only wanted to browse existing, so I deleted all routes, actions, views and tests for new, create, edit, update and destroy.


```BASH
rails generate scaffold EligibilityScreening how_learned:string{20} how_learned_other:string age:string{5} sex:string{5} race:string{5} race_other:string children:string{5} seen_pcp:string{5} marital:string{10} tested_hiv:string{5} tested_hiv_result:string{10} partner_count:string{10} injection_drugs:string{5} partner_injection_drugs:string{5} partner_noninjection_drugs:string{5} partner_hiv_positive:string{10} partner_other_partners:string{5} partner_traded_sex:string{5} partner_man_men:string{5} eligible_q_8_15:string{5} where_live:string{5} where_live_other:string willing_to_refer:string{5} matched_to_ego:string{5} eligible:string{5} name_of_screener:string location_of_screening:string date_of_screening:date time_of_screening:time  referred_for_interview:string{5} referred_appointment_date:date referred_appointment_time:time reason_for_refusal:string{50} reason_for_refusal_other:string --no-assets --no-jbuilder

rails generate scaffold ContactInformation first_name:string middle_name:string last_name:string alternate_names:string dob:date primary_phone_number:string primary_phone_type:string{5} primary_phone_message:string{1} primary_phone_text:string{1} secondary_phone_number:string secondary_phone_type:string{5} secondary_phone_message:string{1} secondary_phone_text:string{1} tertiary_phone_number:string tertiary_phone_type:string{5} tertiary_phone_message:string{1} tertiary_phone_text:string{1} primary_address:string primary_city:string primary_state:string{5} primary_zip:string{10} secondary_address:string secondary_city:string secondary_state:string{5} secondary_zip:string{10} ok_to_mail_negative_test_result:string{1} email:string other_person_relationship:string other_person_phone:string other_person_ok_to_pass_message:string{1} referral_source:string height:string build:string age:integer race:string eye_color:string hair:string other_identifying_marks:string --no-assets --no-jbuilder

rails generate model RailsUser login:string crypted_password:string password_salt:string persistence_token:string single_access_token:string perishable_token:string login_count:integer failed_login_count:integer last_request_at:datetime current_login_at:datetime last_login_at:datetime current_login_ip:string last_login_ip:string

rails generate scaffold TestingFacilitation date_of_visit:date participant_id:string staff_person:string agree_to_use_home_test_kit_at_site:string{10} agree_to_use_home_test_kit_at_site_refusal_reason:string agree_to_take_test_kit_home:string{10} agree_to_take_test_kit_home_refusal_reason:string agree_to_tell_result_of_home_test_kit:string{10} agree_to_tell_result_of_home_test_kit_refusal_reason:string result_of_home_test_kit:string{25} confirmatory_test_referred_location:string confirmatory_test_referred_appointment:datetime confirmatory_test_referred_location_other:string indeterminate_test_option:string{25} indeterminate_test_result:string indeterminate_test_referred_to:string urine_to_test:string{10} urine_to_test_refusal_reason:string urine_to_test_refusal_reason_other:string notes:text

rails generate scaffold InterviewNote participant_id:string interview_date:date interview_notes:text process_notes:text

rails generate scaffold AlterReferralSheet ego_id:string

rails generate model AlterReferral alter_referral_sheet:reference plan_to_refer:boolean first_name:string last_initial:char last_4_cell:string{4} date_of_alter_interview:date alter_id:string date_ego_notified:date date_ego_paid:date

```

Changing some of these fields to use integer codes rather that the answer itself.


```ruby
RailsUser.create(:login => 'test', :password => 'test123!', :password_confirmation =>'test123!')
```




