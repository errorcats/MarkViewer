platform :ios, '12.0'
inhibit_all_warnings!
use_frameworks!

abstract_target 'Common Pods' do
    pod 'EFMarkdown', '5.0.0'

    target 'Mark Viewer'
    target 'Mark Viewer Thumbnail'
end

post_install do |installer|
    installer.pods_project.targets.each do |target|
        target.build_configurations.each do |config|
            config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '12.0'
        end
    end
end
